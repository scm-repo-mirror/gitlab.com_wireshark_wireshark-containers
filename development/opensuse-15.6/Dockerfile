FROM opensuse/leap:15.6
ADD https://gitlab.com/wireshark/wireshark/-/raw/master/tools/rpm-setup.sh /rpm-setup-master.sh
ENV COMMON_ZYPPER_ARGS="--no-confirm --no-recommends"
# OpenSUSE Leap 15.x default gcc is 7.5.0, which has incomplete C++17 support
# https://gcc.gnu.org/onlinedocs/libstdc++/manual/status.html#status.iso.2017
# and won't compile Qt6. See also:
# https://build.opensuse.org/projects/openSUSE:Factory/packages/qt6-base/files/0001-Use-newer-GCC-on-Leap.patch
# Builds against Qt6 (e.g., in gitlab-ci.yml) need to use a recent version.
ENV GCC_VERSION=13
ENV LC_ALL en_US.UTF-8
ENV LANG en_US.UTF-8
ENV LANGUAGE en_US.UTF-8
RUN chmod -v +x rpm-setup*.sh \
	&& printf "export GCC_VERSION=${GCC_VERSION}\n" > /gcc-latest.env \
	&& printf "export CC=gcc-${GCC_VERSION}\n"     >> /gcc-latest.env \
	&& printf "export CXX=g++-${GCC_VERSION}\n"    >> /gcc-latest.env \
	&& ./rpm-setup-master.sh --install-all \
		ccache \
		gcc$GCC_VERSION \
		gcc$GCC_VERSION-c++ \
		zstd \
	&& rpm -qa --queryformat '%10{size}\t%-25{name}\n' | sort -rn | head -n 50 \
	&& zypper clean --all
