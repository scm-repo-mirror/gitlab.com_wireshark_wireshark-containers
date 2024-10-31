FROM archlinux:base-devel
ADD https://gitlab.com/wireshark/wireshark/-/raw/master/tools/arch-setup.sh /arch-setup-master.sh
ENV COMMON_PACMAN_ARGS="--sync --refresh --sysupgrade --needed --noconfirm"
RUN : \
	&& chmod -v +x arch-setup*.sh \
	&& ./arch-setup-master.sh ${COMMON_PACMAN_ARGS} --install-optional --install-test-deps \
	: