FROM fedora
ADD https://gitlab.com/wireshark/wireshark/-/raw/master/tools/rpm-setup.sh /rpm-setup-master.sh
ENV COMMON_DNF_ARGS="--assumeyes --setopt=install_weak_deps=False"
# package_files/254823228 = falcosecurity-libs-0.22.2-1.fc43.x86_64.rpm
# package_files/254823217 = falcosecurity-libs-devel-0.22.2-1.fc43.x86_64.rpm
# package_files/189644464 = falcosecurity-libs-0.20.0-1.fc42.x86_64.rpm
# package_files/189644465 = falcosecurity-libs-devel-0.20.0-1.fc42.x86_64.rpm
# package_files/179075938 = falcosecurity-libs-0.20.0-1.fc41.x86_64.rpm
# package_files/179075927 = falcosecurity-libs-devel-0.20.0-1.fc41.x86_64.rpm
RUN chmod -v +x rpm-setup*.sh \
	&& dnf upgrade -y \
	&& dnf ${COMMON_DNF_ARGS} install \
		https://gitlab.com/geraldcombs/falcosecurity-libs-rpms/-/package_files/254823228/download \
		https://gitlab.com/geraldcombs/falcosecurity-libs-rpms/-/package_files/254823217/download \
	&& ./rpm-setup-master.sh ${COMMON_DNF_ARGS} --install-all ccache \
	&& rpm -qa --queryformat '%10{size}\t%-25{name}\n' | sort -rn | head -n 50 \
	&& yum clean all
