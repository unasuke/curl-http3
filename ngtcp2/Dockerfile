FROM ubuntu:26.04 AS base-fetch
RUN apt-get update && apt-get install -y git

FROM ubuntu:26.04 AS base-build
RUN apt-get update && DEBIAN_FRONTEND="noninteractive" apt-get install -y build-essential pkg-config autoconf libtool tzdata

FROM base-fetch AS fetch-openssl
WORKDIR /root
RUN git clone --depth 1 -b openssl-4.1.1 https://github.com/openssl/openssl

FROM base-build AS build-openssl
COPY --from=fetch-openssl /root/openssl /root/openssl
WORKDIR /root/openssl
RUN ./config --prefix=/openssl --libdir=lib
RUN make -j`nproc`
RUN make install

FROM base-fetch AS fetch-nghttp3
WORKDIR /root
RUN git clone --recursive --depth 1 --shallow-submodules -b v1.19.0 https://github.com/ngtcp2/nghttp3

FROM base-build AS build-nghttp3
WORKDIR /root
COPY --from=fetch-nghttp3 /root/nghttp3 /root/nghttp3
WORKDIR /root/nghttp3
RUN autoreconf -fi
RUN ./configure --prefix=/nghttp3 --enable-lib-only
RUN make -j`nproc`
RUN make install

FROM base-fetch AS fetch-ngtcp2
WORKDIR /root
RUN git clone --depth 1 -b v1.26.0 https://github.com/ngtcp2/ngtcp2

FROM base-build AS build-ngtcp2
WORKDIR /root
COPY --from=fetch-ngtcp2 /root/ngtcp2 /root/ngtcp2
WORKDIR /root/ngtcp2
COPY --from=build-openssl /openssl/ /openssl
COPY --from=build-nghttp3 /nghttp3 /nghttp3
RUN apt-get update && apt-get install -y libev-dev
RUN autoreconf -fi
RUN ./configure PKG_CONFIG_PATH=/openssl/lib/pkgconfig:/nghttp3/lib/pkgconfig \
        LDFLAGS="-Wl,-rpath,/openssl/lib" \
        --prefix=/ngtcp2 \
        --enable-lib-only \
        --with-openssl
RUN make -j`nproc`
RUN make install

FROM base-fetch AS fetch-curl
WORKDIR /root
RUN git clone --depth 1 https://github.com/curl/curl

FROM base-build AS build-curl
RUN apt-get update && apt-get install -y libtool libpsl-dev
COPY --from=fetch-curl /root/curl /root/curl
WORKDIR /root/curl
COPY --from=build-openssl /openssl /openssl
COPY --from=build-nghttp3 /nghttp3 /nghttp3
COPY --from=build-ngtcp2 /ngtcp2 /ngtcp2
RUN autoreconf -fi
RUN PKG_CONFIG_PATH=/openssl/lib/pkgconfig \
        LDFLAGS="-Wl,-rpath,/openssl/lib" \
        ./configure --with-openssl=/openssl \
        --with-nghttp3=/nghttp3 \
        --with-ngtcp2=/ngtcp2 \
        --with-ca-path=/etc/ssl/certs
RUN make -j`nproc`
RUN make install

FROM ubuntu:26.04 AS executor
RUN apt update && apt install -y --no-install-recommends ca-certificates libpsl5 && rm -rf /var/lib/apt/lists/*
COPY --from=build-curl /etc/ld.so.conf.d/libc.conf /etc/ld.so.conf.d/libcurl.conf
COPY --from=build-curl /usr/local/lib/libcurl.so.4 /usr/local/lib/libcurl.so.4
COPY --from=build-curl /usr/local/bin/curl /usr/local/bin/curl
COPY --from=build-curl /openssl/lib/ /openssl/lib/
COPY --from=build-curl /nghttp3/lib/libnghttp3.so.9 /nghttp3/lib/libnghttp3.so.9
COPY --from=build-curl /ngtcp2/lib/libngtcp2.so.16 /ngtcp2/lib/libngtcp2.so.16
COPY --from=build-curl /ngtcp2/lib/libngtcp2_crypto_ossl.so.0 /ngtcp2/lib/libngtcp2_crypto_ossl.so.0
RUN ldconfig
CMD ["bash"]
