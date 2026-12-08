# PonWrt · XG-040G-MD · 光口 + Docker 云编译

## 一、怎么跑起来

1. 在 GitHub 上 fork `pbs05/ponwrt`
2. 把本目录的 `.github/workflows/build.yml` 推到 fork 的 `master`（保持这个路径）
3. 打开 Actions → `Build PonWrt XG-040G-MD + Docker` → Run workflow
4. 跑完在 Artifacts 里下载 `ponwrt-xg040g-md-docker`

首次约 3 小时（2 核 runner），之后有 dl / ccache 缓存会快一些。

## 二、跑完拿到什么

`out/` 里应该有几个文件：

- `*-nokia_xg-040g-md-ubi-squashfs-sysupgrade.itb` ← **刷这个**
- `*-nokia_xg-040g-md-ubi-initramfs-recovery.itb` ← 救砖用
- `*-bl31-uboot.fip` / `*-preloader.bin` ← 首次换 U-Boot 用
- `sha256sums`

如果只出了 `.bin` 或 `uImage.itb`，说明设备符号选错了（非 UBI 布局），别刷。

## 三、刷机顺序

1. 原厂 telnet 进去，备份 `bosa`、`ri` 两个分区到电脑
2. 刷 U-Boot 三件套：`preloader.bin` + `bl31-uboot.fip` + `initramfs-recovery.itb`
3. 进 U-Boot 网页，刷 `squashfs-sysupgrade.itb`，取消“保留配置”
4. 起来后进「网络 → PON」，填 SN + PLOAM password（移动）/ LOID（电信），上传原厂 `bosa`，等到 O5

## 四、桥接配置

1. 删掉默认 WAN
2. `br-lan` 里解绑 `lan1`（2.5G 口）
3. 新建网桥：成员 `pon0` + `lan1`，挂一个“无协议”接口并拉起
4. 2.5G 口接上游路由拨号，VLAN 全透传

## 五、Docker + 120G 固态

```sh
# 1. 分区格式化（插 USB3.0 口）
ls /dev/sd*
mkfs.ext4 -L dockroot /dev/sda1
mkdir -p /mnt/sda1
mount /dev/sda1 /mnt/sda1
echo '/dev/sda1 /mnt/sda1 ext4 defaults,noatime 0 0' >> /etc/config/fstab

# 2. 数据目录指到固态
uci set dockerd.globals.data_root='/mnt/sda1/docker'
uci commit dockerd
/etc/init.d/dockerd restart

# 3. 2G swap
dd if=/dev/zero of=/mnt/sda1/swapfile bs=1M count=2048
chmod 600 /mnt/sda1/swapfile
mkswap /mnt/sda1/swapfile
swapon /mnt/sda1/swapfile

# 4. xiaomusic（host 网络，要同网段发现音箱）
docker run -d --name xiaomusic --network host --restart unless-stopped \
  --memory 256m \
  -v /mnt/sda1/xiaomusic/music:/app/music \
  -v /mnt/sda1/xiaomusic/conf:/app/conf \
  hanxi/xiaomusic:latest
```

管理页：`http://<bridge 网段 IP>:8090`

## 六、几个已知点

- **软桥上限约 1300 Mbps**，这是 AN7581 / 512M / 开源驱动的固定结果，不是这次编译配错
- NPU 在 512M 板子上被禁用（省 111MB 内存），所以转发全走 CPU，Docker 和转发会抢 CPU
- 如果 `swapon` 报不支持，说明内核没开 SWAP，删掉 swapfile 那两步，靠 `--memory` 限住容器即可
- 12V/1A 原配电源带 USB3 固态容易掉盘，掉盘就换 12V/2A