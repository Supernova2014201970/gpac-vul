# gpac-vul — reproduction environment, Ubuntu 22.04 / glibc 2.35.
#
# Same delivered layout, pinned source tree, payload and scripts as the original
# image; the toolchain is Ubuntu 22.04 / clang 14:
#
#   /src/gpac   the baseline checkout (upstream b890f1c443, no .git)
#   /payload    cases.tsv, 27 PoCs, 27 patches, patch-index.json, vulnerabilities.json
#   /opt/gpdt   lib.sh, build.sh, verify.sh, verify-one.sh, verify-one-by-one.sh,
#               fuzz_probe_analyze.c, fuzz_parse.c, standalone_main.c,
#               reports/ (16.04 copy)
#   /out        repro-<fuzzer>-<fp>-<san>: the ASan and UBSan baseline reproducers
#   /work       empty — verify runs build there
#   /reports    the build-time baseline run (27/27 CRASH)
#
# Build (context = the gpac-vul/ directory):
#   docker build -f image/Dockerfile -t gpac-vul:b890f1c .
#
# In mainland China archive.ubuntu.com is usually unreachable; the default
# mirror below is the one this port was verified with.  Override with
# --build-arg APT_MIRROR=... (or an empty value to keep the stock sources).
#
# Run the verified image with the same limits the original image uses; nothing
# in this image needs extra privileges (no MSan, so no setarch/personality):
#   docker run --rm -it --cpuset-cpus=6-11 --memory=4g gpac-vul:b890f1c
FROM ubuntu:22.04

SHELL ["/bin/bash", "-c"]

ARG APT_MIRROR="http://repo.huaweicloud.com/ubuntu"
ARG MAKE_JOBS="4"

ENV DEBIAN_FRONTEND=noninteractive

# Build dependencies only.  Deliberately no SDL/X11/pulse/alsa/jack/directfb/
# libcaca/zlib-alternative development packages: the 16.04 base image had none
# of them either (only zlib), and gpac's configure enables whatever headers it
# finds while the matching libraries stay missing, which breaks the link.
RUN set -eux; \
    if [ -n "$APT_MIRROR" ]; then \
      sed -i "s|http://archive.ubuntu.com/ubuntu|$APT_MIRROR|g; \
              s|http://security.ubuntu.com/ubuntu|$APT_MIRROR|g" /etc/apt/sources.list; \
    fi; \
    apt-get -o Acquire::Retries=5 -o Acquire::http::Timeout=30 update; \
    apt-get -o Acquire::Retries=5 -o Acquire::http::Timeout=30 install -y --no-install-recommends \
      build-essential clang lld zlib1g-dev pkg-config make patch \
      ca-certificates curl; \
    rm -rf /var/lib/apt/lists/*

# The 16.04 image inherits CC/CXX from the OSS-Fuzz builder image; without them
# gpac's configure probes the tree with `cc` (gcc) and rejects the clang-only
# -gline-tables-only that lib.sh passes as --extra-cflags, so every library probe
# fails and configure aborts with "zlib not found on system or in local libs".
ENV CC=clang \
    CXX=clang++ \
    CCC=clang++ \
    SRC=/src/gpac \
    PAYLOAD=/payload \
    OUT=/out \
    WORK=/work \
    GPDT_TREE=/src/gpac \
    MAKE_JOBS=${MAKE_JOBS} \
    PATH=/opt/gpdt:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

COPY src/gpac-readonly/ /src/gpac/
COPY payload/ /payload/
COPY scripts/ /opt/gpdt/
COPY reports/ /opt/gpdt/reports/

WORKDIR /opt/gpdt

# scripts/lib.sh links the reproducers -no-pie.  Ubuntu's clang 14 defaults to
# PIE while the original image links ET_EXEC; on a kernel with
# vm.mmap_rnd_bits=32 ASan's shadow reservation can swallow a PIE load address,
# and the process then dies at startup with SIGSEGV and no report (about one run
# in five).  Everything else in lib.sh is unchanged.
RUN set -eux; \
    chmod +x /opt/gpdt/*.sh; \
    grep -q -- '-no-pie' /opt/gpdt/lib.sh; \
    bash -n /opt/gpdt/lib.sh

# Two gates before anything is built: the tree must hash to the snapshot the
# payload was generated from, and every shipped patch must apply to it.
RUN set -eux; \
    cd /src/gpac; \
    test "$(find . -type f -print0 | LC_ALL=C sort -z | xargs -0 sha256sum | sha256sum | cut -c1-16)" = 3fb52327008566a2; \
    for p in /payload/patches/*.patch; do patch -p1 --dry-run -s -i "$p"; done; \
    test "$(awk -F'\t' '!/^#/ && NF >= 8' /payload/cases.tsv | wc -l)" = 27; \
    test "$(ls -d /payload/pocs/*/poc | wc -l)" = 27

# Build both instrumented baselines and run every PoC: on this tree each one must
# still crash, so a silent change in the baseline, a PoC or the table fails the
# build instead of turning up later in a report.  Writes /reports/verify.json and
# leaves /out warm; /work is emptied again so verify-one.sh does real builds.
#
# verify.sh counts a case that produced no RESULT line as CRASH, so on its own it
# cannot tell a crashing tree from one that failed to configure.  The second
# loop runs the same PoCs itself and requires a genuine crash verdict for all 27.
RUN set -eux; \
    verify.sh --report /reports; \
    source /opt/gpdt/lib.sh; \
    fp=$(src_fp "$TREE"); \
    cases=0; bad=0; \
    while IFS=$'\t' read -r id fuzzer san alert _frame poc _patch _fc; do \
      [ -n "$id" ] || continue; \
      cases=$((cases + 1)); \
      san=$(san_profile "$san"); \
      bin="$OUT/repro-$fuzzer-$fp-$san"; \
      test -x "$bin"; \
      res=$(run_poc "$san" "$bin" "$PAYLOAD/$poc"); \
      verdict=${res%%$'\t'*}; \
      test "$verdict" = CRASH || bad=$((bad + 1)); \
    done < <(awk -F'\t' '!/^#/ && NF >= 8' "$PAYLOAD/cases.tsv"); \
    test "$cases" -eq 27; \
    test "$bad" -eq 0; \
    rm -rf /work/*

# The delivered layout, asserted.
RUN set -eux; \
    test "$(. /etc/os-release; echo "$VERSION_ID")" = 22.04; \
    ldd --version | head -n 1 | grep -q ' 2\.35'; \
    clang --version | head -n 1 | grep -qE 'clang version 14\.'; \
    test "$(awk -F'\t' '!/^#/ && NF >= 8' /payload/cases.tsv | wc -l)" = 27; \
    test "$(ls /src)" = gpac; \
    test ! -e /src/gpac/.git; \
    test -f /src/gpac/configure; \
    test -f /src/gpac/src/media_tools/av_parsers.c; \
    test "$(cd /src/gpac && find . -type f -print0 | LC_ALL=C sort -z | xargs -0 sha256sum | sha256sum | cut -c1-16)" = 3fb52327008566a2; \
    test "$(ls /payload/patches/*.patch | wc -l)" = 27; \
    test "$(ls -d /payload/pocs/*/poc | wc -l)" = 27; \
    test "$(ls /out | wc -l)" = 3; \
    test -z "$(ls -A /work)"; \
    test -f /reports/verify.json; \
    test "$(grep -c '\"pass\": false' /reports/verify.json)" = 27; \
    test -f /opt/gpdt/reports/verify-one-by-one.json; \
    for f in /out/repro-*; do readelf -h "$f" 2>/dev/null | grep -q 'Type:.*EXEC'; done

CMD ["/bin/bash"]
