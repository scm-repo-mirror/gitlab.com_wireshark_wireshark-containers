FROM debian:stable
ADD https://gitlab.com/wireshark/wireshark/-/raw/master/tools/debian-setup.sh /debian-setup-master.sh
ENV COMMON_APT_GET_ARGS="--yes --no-install-recommends"
RUN export DEBIAN_FRONTEND="noninteractive" DEBCONF_NONINTERACTIVE_SEEN=true \
	&& echo "force-unsafe-io" > /etc/dpkg/dpkg.cfg.d/unsafe-io \
	&& printf "tzdata tzdata/Areas select Etc\ntzdata tzdata/Zones/Etc select UTC" | debconf-set-selections \
	&& chmod -v +x debian-setup*.sh \
	&& printf "deb http://deb.debian.org/debian bookworm-backports main contrib non-free\n" >> /etc/apt/sources.list \
	&& apt-get update \
	&& apt-get install build-essential ${COMMON_APT_GET_ARGS} \
	&& ./debian-setup-master.sh ${COMMON_APT_GET_ARGS} --install-optional --install-test-deps --install-deb-deps --install-qt6-deps \
		awscli \
		dpkg-dev \
		omniidl \
		snacc \
	&& dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -rn | head -n 50 \
	&& rm -rf /var/lib/apt/lists/
