```sh
mkdir andro
```
cd /path/to/sites
```sh
cp strongs_p ../andro/ -r
```

```sh
cp strongs_p_g ../andro/ -r
```

```sh
cp e ../andro/ -r
```

```sh
cp g ../andro/ -r
```

```sh
cd ../andro
```

```sh
find . -name '*.html' -exec sed -i 's|/strongs_p|../../strongs_p|g' {} +
```

```sh
find . -name '*.html' -exec sed -i 's|https://t.noit.pro||g' {} +
```
cat e/ruth/1.html | grep siteRoot -A 7 # finding out that javascript still has / links not relative links
```sh
find . -name '*.html' -exec sed -i "s|'/e'|'../../e'|g" {} +
```

```sh
find . -name '*.html' -exec sed -i "s|'/g'|'../../g'|g" {} +
```
now we're golden :)
```sh
zip bibele_andr.zip . -r
```

```sh
gh release create v1.0-android bibele_andr.zip   --repo ewilpeers/bible   --title "v1.0-android"   --notes "Bible data release for Android (relative loc)"
```
# for local independent (refsources too):
```sh
https://www.digitale-sammlungen.de/en/view/bsb10914821?page=38 -> ../../gluck1/00038.png
```