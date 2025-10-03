ARG ATLAS_IMAGE

FROM ${ATLAS_IMAGE}

ARG UID
ARG GID
ARG HOST_USER

USER root

# Install utils
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
    apt-utils less vim \
    && rm -rf /var/lib/apt/lists/*

# Add /etc/vim/vimrc.local
RUN echo "runtime! defaults.vim" > /etc/vim/vimrc.local \
    && echo "let g:skip_defaults_vim = 1" >> /etc/vim/vimrc.local  \
    && echo "set mouse=" >> /etc/vim/vimrc.local

# Uncomment alias from /root/.bashrc
RUN sed -i 's/^# alias/alias/' /root/.bashrc

# Add the group (if not existing) then add the user to the group
RUN id --name --group ${GID} || \
    addgroup --gid ${GID} ${HOST_USER} && \
    id --name --user ${UID} || \
    adduser --gecos GECOS --disabled-password --uid ${UID} --gid ${GID} ${HOST_USER}

# Uncomment alias from /root/.bashrc
RUN sed -i 's/^#alias/alias/' /home/${HOST_USER}/.bashrc

# Change ownership of all files to the specified user and group
RUN chown ${UID}:${GID} ./
RUN find . \! -type l -not -path "./atlas/static/node_modules/*" | xargs chown ${UID}:${GID}