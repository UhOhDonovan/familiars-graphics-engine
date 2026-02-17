FROM debian:stable

# Set Non-Interactive Mode
ARG DEBIAN_FRONTEND=noninteractive

# Set Timezone
ARG TZ="America/Chicago"
RUN echo "${TZ}" > /etc/localtime && \
	echo "${TZ}" > /etc/timezone

# Install Dependencies
RUN apt-get update && apt-get install --no-install-recommends -y \
	git \
	g++ \
	gcc \
	make \
	gdb \
	cmake \
	wget \
	openssl \
	ca-certificates \
	unzip \
	libwayland-dev \
	libxkbcommon-dev \
	xorg-dev

# Install GLFW
RUN wget 'https://github.com/glfw/glfw/releases/download/3.4/glfw-3.4.zip' \
	&& unzip glfw-3.4.zip \
	&& mkdir $PWD/glfw-3.4/build \
	&& cmake -S $PWD/glfw-3.4 -B $PWD/glfw-3.4/build \
	&& cmake --build $PWD/glfw-3.4/build \
	&& make install -C $PWD/glfw-3.4/build --directory=$PWD/glfw-3.4/build \
	&& rm -rf glfw-3.4*
	