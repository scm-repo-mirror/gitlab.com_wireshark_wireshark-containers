FROM ubuntu:24.04
ADD https://gitlab.com/wireshark/wireshark/-/raw/master/tools/debian-setup.sh /debian-setup-master.sh
ADD https://gitlab.com/wireshark/wireshark/-/raw/release-4.2/tools/debian-setup.sh /debian-setup-4.2.sh
ENV COMMON_APT_GET_ARGS="--yes --no-install-recommends"
ENV CLANG_VERSION=20
ENV GCC_VERSION=14
ENV GLAB_VERSION=1.46.1
ENV MINIO_MC_VERSION=2024-07-03T20-17-25Z
ENV MINIO_MC_SHA256=3a825efd7af6f455d63c732b923fa0db108585192db875797b71f1dc506644aa
# NOTE: Ensure that we provide clang-[xy] versions used in .gitlab-ci.yml in each active Wireshark branch.
RUN export DEBIAN_FRONTEND="noninteractive" DEBCONF_NONINTERACTIVE_SEEN=true \
	&& echo "force-unsafe-io" > /etc/dpkg/dpkg.cfg.d/unsafe-io \
	&& printf "tzdata tzdata/Areas select Etc\ntzdata tzdata/Zones/Etc select UTC" | debconf-set-selections \
	&& chmod -v +x debian-setup*.sh \
	&& apt-get update \
	&& apt-get upgrade --yes \
	&& apt-get install build-essential gnupg apt-utils ca-certificates curl ${COMMON_APT_GET_ARGS} \
	&& curl https://apt.llvm.org/llvm-snapshot.gpg.key 2> /dev/null | tee /etc/apt/trusted.gpg.d/apt.llvm.org.asc \
	&& echo "deb http://apt.llvm.org/jammy/ llvm-toolchain-jammy-$CLANG_VERSION main" > /etc/apt/sources.list.d/clang-$CLANG_VERSION.list \
	&& printf "export CLANG_VERSION=$CLANG_VERSION\n" > /clang-latest.env \
	&& printf "export CC=clang-$CLANG_VERSION\n"     >> /clang-latest.env \
	&& printf "export CXX=clang++-$CLANG_VERSION\n"  >> /clang-latest.env \
	&& printf "export GCC_VERSION=$GCC_VERSION\n" > /gcc-latest.env \
	&& printf "export CC=gcc-$GCC_VERSION\n"     >> /gcc-latest.env \
	&& printf "export CXX=g++-$GCC_VERSION\n"    >> /gcc-latest.env \
	&& ./debian-setup-4.2.sh ${COMMON_APT_GET_ARGS} --install-optional --install-qt5-deps \
	&& ./debian-setup-master.sh ${COMMON_APT_GET_ARGS} --install-all \
	clang-$CLANG_VERSION \
	clang-tidy-$CLANG_VERSION \
	clang-tools-$CLANG_VERSION \
	libclang-rt-$CLANG_VERSION-dev \
	gcc-$GCC_VERSION \
	g++-$GCC_VERSION \
	colorized-logs \
	cppcheck \
	doxygen \
	fakeroot \
	graphviz \
	jq \
	lintian \
	locales \
	omniidl \
	python3-pygments \
	shellcheck \
	sloccount \
	esnacc \
	snacc \
	xxhash \
	zip \
	zstd \
	&& curl --fail-with-body --location --output /usr/local/bin/mc https://dl.min.io/client/mc/release/linux-amd64/archive/mc.RELEASE.$MINIO_MC_VERSION \
	&& echo "$MINIO_MC_SHA256  /usr/local/bin/mc" | shasum --algorithm 256 --check \
	&& chmod u=rwx,go=rx /usr/local/bin/mc \
	&& (cd /tmp ; curl -JLO https://gitlab.com/gitlab-org/cli/-/releases/v${GLAB_VERSION}/downloads/glab_${GLAB_VERSION}_Linux_x86_64.deb ; dpkg --install /tmp/glab_${GLAB_VERSION}_Linux_x86_64.deb ) \
	&& locale-gen en_US.UTF-8 \
	&& dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -rn | head -n 50 \
	&& rm -rf /var/lib/apt/lists/ \
	&& :

ENV LC_ALL en_US.UTF-8
ENV LANG en_US.UTF-8
ENV LANGUAGE en_US.UTF-8
