FROM ubuntu:22.04
ADD https://gitlab.com/wireshark/wireshark/-/raw/master/tools/debian-setup.sh /debian-setup-master.sh
ADD https://gitlab.com/wireshark/wireshark/-/raw/release-4.2/tools/debian-setup.sh /debian-setup-4.2.sh
ENV COMMON_APT_GET_ARGS="--yes --no-install-recommends"
# NOTE: Ensure that we provide clang-[xy] versions used in .gitlab-ci.yml in each active Wireshark branch.
RUN export DEBIAN_FRONTEND="noninteractive" DEBCONF_NONINTERACTIVE_SEEN=true \
	&& echo "force-unsafe-io" > /etc/dpkg/dpkg.cfg.d/unsafe-io \
	&& printf "tzdata tzdata/Areas select Etc\ntzdata tzdata/Zones/Etc select UTC" | debconf-set-selections \
	&& chmod -v +x debian-setup*.sh \
	&& apt-get update \
	&& apt-get upgrade --yes \
	&& apt-get install build-essential gnupg apt-utils ca-certificates curl ${COMMON_APT_GET_ARGS} \
	&& curl https://apt.llvm.org/llvm-snapshot.gpg.key 2> /dev/null | tee /etc/apt/trusted.gpg.d/apt.llvm.org.asc \
	&& echo "deb http://apt.llvm.org/jammy/ llvm-toolchain-jammy-17 main" > /etc/apt/sources.list.d/clang-17.list \
	&& printf "export CLANG_VERSION=17\n" > /clang-latest.env \
	&& printf "export CC=clang-17\n"     >> /clang-latest.env \
	&& printf "export CXX=clang++-17\n"  >> /clang-latest.env \
	&& ./debian-setup-4.2.sh ${COMMON_APT_GET_ARGS} --install-optional --install-qt5-deps \
	&& ./debian-setup-master.sh ${COMMON_APT_GET_ARGS} --install-all \
	awscli \
	clang-17 \
	clang-tidy-17 \
	clang-tools-17 \
	libclang-rt-17-dev \
	colorized-logs \
	cppcheck \
	doxygen \
	fakeroot \
	gcc-10 g++-10 \
	graphviz \
	jq \
	lintian \
	locales \
	omniidl \
	python3-pygments \
	shellcheck \
	sloccount \
	snacc \
	zip \
	&& (cd /tmp ; curl -JLO https://gitlab.com/gitlab-org/cli/-/releases/v1.34.0/downloads/glab_1.34.0_Linux_x86_64.deb ; dpkg --install /tmp/glab_1.34.0_Linux_x86_64.deb ) \
	&& locale-gen en_US.UTF-8 \
	&& dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -rn | head -n 50 \
	&& rm -rf /var/lib/apt/lists/ \
	:

ENV LC_ALL en_US.UTF-8
ENV LANG en_US.UTF-8
ENV LANGUAGE en_US.UTF-8
