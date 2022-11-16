FROM centos:7
# This is used in the release-3.6 branch but not 4.0 or later.
ADD https://gitlab.com/wireshark/wireshark/-/raw/release-3.6/tools/rpm-setup.sh /rpm-setup-3.6.sh
ENV COMMON_YUM_ARGS="--assumeyes --setopt=install_weak_deps=False"
RUN chmod -v +x rpm-setup*.sh \
	&& yum -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm \
	&& yum upgrade -y \
	&& ./rpm-setup-3.6.sh ${COMMON_YUM_ARGS} --install-optional --install-rpm-deps \
		ccache \
		rpm-build \
	&& rpm -qa --queryformat '%10{size}\t%-25{name}\n' | sort -rn | head -n 50 \
	&& yum clean all
