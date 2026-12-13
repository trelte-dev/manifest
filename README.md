# trelte-dev manifest

LineageOS 21 for the Galaxy Note 4 Exynos (SM-N910C, trelte), on the LineageOS-UL base.

## Sync

```
repo init -u https://github.com/LineageOS-UL/android.git -b lineage-21.0 --git-lfs
mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/trelte.xml https://raw.githubusercontent.com/trelte-dev/manifest/lineage-21/trelte.xml
repo sync
```

## Build

```
source build/envsetup.sh
breakfast trelte
m bacon
```
