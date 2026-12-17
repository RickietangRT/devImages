# pipeline/talos/extensions/zot-image — zot 的 Talos system extension 镜像构建。
#
# ⚠ 构建上下文根目录只允许两项：manifest.yaml + rootfs/（Talos 拒绝其他），
#   zot 二进制和 glibc 从上游官方镜像多阶段拷入，不进仓库。
#
# 构建（Apple container，amd64）：
#   container build --platform linux/amd64 -t ghcr.io/rickietangrt/talos-zot:1.0.0 pipeline/talos/extensions/zot-image
# 推送（需先 container registry login ghcr.io）：
#   container image push ghcr.io/rickietangrt/talos-zot:1.0.0
#
# 上游镜像的 zot 二进制是动态链接（Debian 基底，解释器 /lib64/ld-linux-x86-64.so.2）
# —— 扩展服务容器根即 chroot 根，把 lib 目录整体拷进容器根即可解析。
# ⚠ /lib64 在 Debian 里是符号链接（→ usr/lib64 → lib/x86_64-linux-gnu），
#   COPY 会原样拷链接造成悬空 —— ld-linux 必须从真实路径拷（冒烟测试实证）。
FROM ghcr.io/project-zot/zot:v2.1.24 AS zot
FROM scratch
COPY --from=zot /usr/local/bin/zot-linux-amd64 /rootfs/usr/local/lib/containers/zot/zot
COPY --from=zot /lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 /rootfs/usr/local/lib/containers/zot/lib64/ld-linux-x86-64.so.2
COPY --from=zot /lib/x86_64-linux-gnu /rootfs/usr/local/lib/containers/zot/lib/x86_64-linux-gnu
COPY --from=zot /usr/lib/x86_64-linux-gnu /rootfs/usr/local/lib/containers/zot/usr/lib/x86_64-linux-gnu
COPY manifest.yaml /manifest.yaml
COPY rootfs /rootfs
