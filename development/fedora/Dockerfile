FROM fedora
ADD https://gitlab.com/wireshark/wireshark/-/raw/master/tools/rpm-setup.sh /rpm-setup-master.sh
ENV COMMON_DNF_ARGS="--assumeyes --setopt=install_weak_deps=False"
RUN chmod -v +x rpm-setup*.sh \
	&& dnf upgrade -y \
	&& dnf ${COMMON_DNF_ARGS} install \
		https://gitlab.com/geraldcombs/falcosecurity-libs-rpms/-/package_files/179075938/download \
		https://gitlab.com/geraldcombs/falcosecurity-libs-rpms/-/package_files/179075927/download \
	&& ./rpm-setup-master.sh ${COMMON_DNF_ARGS} --install-all ccache \
	&& rpm -qa --queryformat '%10{size}\t%-25{name}\n' | sort -rn | head -n 50 \
	&& yum clean all
