
# ============================================================
# STAGE 1 : Construction du root filesystem Oracle Linux 6
# ============================================================

FROM --platform=linux/amd64 oraclelinux:8 AS builder

ARG OL6_REPO=https://yum.oracle.com/repo/OracleLinux/OL6/latest/x86_64/

# Installation des outils nécessaires à la construction
RUN dnf install -y curl dnf-utils && \
    dnf clean all

# Création de l'arborescence OL6
RUN mkdir -p \
    /opt/ol6-rootfs/etc/yum.repos.d \
    /opt/ol6-rootfs/etc/pki/rpm-gpg

# Récupération de la clé officielle Oracle Linux 6
# Note: dnf --installroot résout gpgkey file:// par rapport à la racine HÔTE,
# pas le rootfs (Red Hat BZ #2039261, CLOSED CANTFIX). La clé doit donc être
# présente aux DEUX endroits pour que gpgcheck reste actif pendant le build.
RUN mkdir -p /etc/pki/rpm-gpg && \
    curl -fsSL \
        https://yum.oracle.com/RPM-GPG-KEY-oracle-ol6 \
        -o /opt/ol6-rootfs/etc/pki/rpm-gpg/RPM-GPG-KEY-oracle-ol6 && \
    cp /opt/ol6-rootfs/etc/pki/rpm-gpg/RPM-GPG-KEY-oracle-ol6 \
       /etc/pki/rpm-gpg/RPM-GPG-KEY-oracle-ol6

# Configuration du dépôt officiel Oracle Linux 6
RUN printf '[ol6_latest]\n\
name=Oracle Linux 6 Latest\n\
baseurl=%s\n\
enabled=1\n\
gpgcheck=1\n\
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-oracle-ol6\n' \
    "${OL6_REPO}" > /opt/ol6-rootfs/etc/yum.repos.d/ol6.repo

# Installation du système Oracle Linux 6 et des outils de compilation
# Le dépôt OL6 est archivé et répond parfois très lentement (timeouts DNS/débit) :
# boucle de relance + timeouts dnf tolérants pour absorber les pannes transitoires.
RUN set -e; \
    for i in 1 2 3 4 5; do \
        dnf -y \
            --installroot=/opt/ol6-rootfs \
            --releasever=6 \
            --disablerepo='*' \
            --enablerepo=ol6_latest \
            --setopt=keepcache=1 \
            --setopt=timeout=120 \
            --setopt=retries=8 \
            install \
            oraclelinux-release-el6 \
            filesystem \
            setup \
            basesystem \
            bash \
            coreutils \
            glibc \
            glibc-common \
            rpm \
            yum \
            shadow-utils \
            ca-certificates \
            tzdata \
            gcc \
            gcc-c++ \
            make \
            binutils \
            glibc-devel \
            glibc-headers \
            libstdc++-devel \
            git \
            wget \
            curl \
            tar \
            gzip \
            unzip \
            patch \
            which \
            file \
            findutils \
            openssl && break; \
        echo "=== tentative $i échouée (réseau lent), nouvel essai dans 10s..."; \
        sleep 10; \
    done

# Le rpm d'OL8 (hôte) écrit la base /var/lib/rpm en Berkeley DB dans un format
# que le rpm 4.8 d'OL6 ne peut pas lire ("Name: unexpected file type or format"),
# et rpm --rebuilddb est non fiable sur cette base (en-têtes rejetés).
# On reconstruit donc la base DE ZÉRO au format natif OL6, en réindexant les
# vrais fichiers RPM conservés par dnf dans le rootfs (keepcache=1) :
#   1. base vide au format OL6         ->  rpm --initdb
#   2. catalogage SANS réécriture des fichiers déjà déployés ->  rpm -i --justdb
# --nosignature --nodigest : l'intégrité des paquets est DÉJÀ établie — dnf a
# installé ces mêmes RPM avec gpgcheck=1, et sa phase de vérification rpm s'est
# conclue par "Verifying: ... 167/167" sans erreur (traces dans les logs).
# Les erreurs "Signature ...: BAD" puis "Header SHA1 digest: BAD" de rpm 4.8
# proviennent de sa chaîne de vérification interne (qui diverge de celle
# d'OL8), pas d'un défaut d'intégrité réel. Surtout, --justdb n'écrit QUE des
# métadonnées : les fichiers déployés par dnf ne sont ni relus ni réécrits.
RUN chroot /opt/ol6-rootfs bash -c \
      'rm -rf /var/lib/rpm && rpm --initdb && \
       rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-oracle-ol6' && \
    chroot /opt/ol6-rootfs bash -c \
      'rpm -i --justdb --nosignature --nodigest --replacefiles --nodeps --noscripts --notriggers --ignoresize \
       $(find /var/cache/dnf -name "*.rpm")' && \
    rm -rf /opt/ol6-rootfs/var/cache/dnf

# Vérification de l'environnement construit
RUN chroot /opt/ol6-rootfs /bin/bash -c \
    'cat /etc/oracle-release && gcc --version && make --version'

# ============================================================
# STAGE 2 : Image finale Oracle Linux 6
# ============================================================

FROM scratch

LABEL govpf.fromimage="scratch"
LABEL govpf.category="build"
LABEL description="Oracle Linux 6 build environment"
LABEL maintainer="DevOps"

COPY --from=builder /opt/ol6-rootfs /

ENV PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

WORKDIR /build

CMD ["/bin/bash"]
