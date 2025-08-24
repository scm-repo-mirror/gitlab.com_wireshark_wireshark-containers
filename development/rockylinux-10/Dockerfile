FROM rockylinux/rockylinux:10
ADD https://gitlab.com/wireshark/wireshark/-/raw/master/tools/rpm-setup.sh /rpm-setup-master.sh
# Repositories are listed at https://wiki.rockylinux.org/rocky/repo/.
# CRB is "Code Ready Builder", where -devel packages live
# Devel is a CentOS repository with some extra -devel packages not (yet?) in RHEL
ENV COMMON_DNF_ARGS="--assumeyes --setopt=install_weak_deps=False"
# falcosecurity-libs packages are the Fedora 41 ones (jsoncpp SONAME is newer on F42)
RUN chmod -v +x rpm-setup*.sh \
	&& dnf -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm \
	&& dnf upgrade -y \
	&& dnf -y install dnf-plugins-core \
	&& dnf repolist all \
	&& dnf config-manager --enable crb \
	&& dnf config-manager --enable devel \
	&& curl --remote-header-name --location --remote-name https://gitlab.com/geraldcombs/falcosecurity-libs-rpms/-/package_files/179075938/download \
	&& curl --remote-header-name --location --remote-name https://gitlab.com/geraldcombs/falcosecurity-libs-rpms/-/package_files/179075927/download \
	&& dnf ${COMMON_DNF_ARGS} install falcosecurity-libs-*.rpm \
	&& rm falcosecurity-libs-*.rpm \
	&& ./rpm-setup-master.sh ${COMMON_DNF_ARGS} --install-optional --install-rpm-deps --install-qt6-deps \
		ccache \
		rpm-build \
	&& rpm -qa --queryformat '%10{size}\t%-25{name}\n' | sort -rn | head -n 50 \
	&& dnf clean all
