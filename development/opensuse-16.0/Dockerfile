FROM opensuse/leap:16.0
ADD https://gitlab.com/wireshark/wireshark/-/raw/master/tools/rpm-setup.sh /rpm-setup-master.sh
ENV COMMON_ZYPPER_ARGS="--no-confirm --no-recommends"
ENV LC_ALL en_US.UTF-8
ENV LANG en_US.UTF-8
ENV LANGUAGE en_US.UTF-8
RUN chmod -v +x rpm-setup*.sh \
	&& ./rpm-setup-master.sh --install-optional --install-rpm-deps --install-qt6-deps \
		ccache \
		zstd \
	&& rpm -qa --queryformat '%10{size}\t%-25{name}\n' | sort -rn | head -n 50 \
	&& zypper clean --all
