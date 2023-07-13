# To do:
# - Remove unversioned clang-tools.

FROM ubuntu:22.04
ADD https://gitlab.com/wireshark/wireshark/-/raw/master/tools/debian-setup.sh /debian-setup-master.sh
ENV COMMON_APT_GET_ARGS="--yes --no-install-recommends"
# NOTE: Ensure that we provide clang-[xy] versions used in .gitlab-ci.yml in each active Wireshark branch.
RUN export DEBIAN_FRONTEND="noninteractive" DEBCONF_NONINTERACTIVE_SEEN=true \
	&& echo "force-unsafe-io" > /etc/dpkg/dpkg.cfg.d/unsafe-io \
	&& printf "tzdata tzdata/Areas select Etc\ntzdata tzdata/Zones/Etc select UTC" | debconf-set-selections \
	&& chmod -v +x debian-setup*.sh \
	&& apt-get update \
	&& apt-get install build-essential gnupg apt-utils ca-certificates curl ${COMMON_APT_GET_ARGS} \
	&& curl https://apt.llvm.org/llvm-snapshot.gpg.key 2> /dev/null | tee /etc/apt/trusted.gpg.d/apt.llvm.org.asc \
	&& echo "deb http://apt.llvm.org/jammy/ llvm-toolchain-jammy-16 main" > /etc/apt/sources.list.d/clang-16.list \
	&& echo "deb http://apt.llvm.org/jammy/ llvm-toolchain-jammy-15 main" > /etc/apt/sources.list.d/clang-15.list \
	&& printf "export CLANG_VERSION=16\n" > /clang-latest.env \
	&& printf "export CC=clang-16\n"     >> /clang-latest.env \
	&& printf "export CXX=clang++-16\n"  >> /clang-latest.env \
	&& apt-get update \
	&& apt-get upgrade --yes \
	&& ./debian-setup-master.sh ${COMMON_APT_GET_ARGS} --install-all \
	awscli \
	clang-16 \
	clang-tools-16 \
	libclang-rt-16-dev \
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
	&& locale-gen en_US.UTF-8 \
	&& dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -rn | head -n 50 \
	&& rm -rf /var/lib/apt/lists/ \
	&& apt-get install clang-15 clang-tools-15 ${COMMON_APT_GET_ARGS} \
	&& apt-get -f install libclang-rt-15-dev -o DPkg::options::="--force-overwrite" ${COMMON_APT_GET_ARGS} \
	:
