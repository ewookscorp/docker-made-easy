# Docker Made Easy

Companion files for the Ubuntu Server 26.04 LTS edition by Sami Taipaleenmäki.

**[Download Port-Kit.zip](https://github.com/ewookscorp/docker-made-easy/releases/download/v1.0.0/Port-Kit.zip)** · Version 1.0.0 · 28 KB

Choose **Port-Kit.zip** under release assets. GitHub’s automatic source archives contain the download instructions.

## Start here

Use a disposable Ubuntu machine with Docker Engine and the Compose plugin installed as described in the book. Save the ZIP in your Ubuntu home directory. If you already have a folder called `~/port`, keep it separate from this exercise.

```bash
cd ~
unzip Port-Kit.zip
cd ~/port
bash ops/check.sh
```

Look for `Ready for the first lab.` Then open the Harbour Log chapter and follow Labs 01–12 in order.

The kit also includes Departures, Port News, Beacon, a local registry, backup and recovery scripts, 20 troubleshooting cases and the Arrivals database exercise. Some tests fail deliberately. Keep the services local and use fictional data.

## Check the download

Run `sha256sum ~/Port-Kit.zip` on Ubuntu. The SHA-256 digest for version 1.0.0 is

```text
534e07f002046e369db7cc2859da3b7fcacedfee3c0af87400483c7457efb64e
```

Keep a clean copy of the archive. Your working directory may contain passwords, keys and backups after you complete the labs.

