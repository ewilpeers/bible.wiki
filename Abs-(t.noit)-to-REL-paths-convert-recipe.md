
```sh
cp strongs_p ../andro/ -r
```

```sh
cp strongs_p_g ../andro/ -r
```

# here
```sh
mkdir andro
```
cd /path/to/sites
```sh
cp e ../andro/ -r
```

```sh
cp g ../andro/ -r
```

```sh
cd ../andro
```
# --l3 un --local
```sh
find . -name '*.html' -exec sed -i 's|/strongs_p|../../strongs_p|g' {} +
```

```sh
find . -name '*.html' -exec sed -i 's|https://t.noit.pro||g' {} +
```

# now for --local remove href to samlungen images:
```sh
find . -name "*.html" -exec perl -pi -e '
  s#https://www\.digitale-sammlungen\.de/en/view/([^?]+)\?page=(\d+)#
    "../../gluck1/" . $1 . "_" . sprintf("%05d", $2) . ".jpg"
  #ge
' {} +
```
### and the lnb broken rev pages too (redir to jd):
```sh
find . -name "*.html" -exec perl -pi -e '
  s~https://gramatas\.lndb\.lv/periodika2-viewer/\?lang=fr#panel:pp\|issue:\d+\|page:(\d+)~
    "../../jd_1698/" . sprintf("%05d", $1) . ".jpeg"
  ~ge
' {} +
```
# pack - now we're golden :)
```sh
tar zcf 1.1.2--l3.tar e g
```

```sh
gh release create 1.1.2--l3.tar   --repo ewilpeers/bible   --title "1.1.2--l3"   --notes "Bible data release for Android (relative loc)"
```

# old notes (now shipped in std as relative, besides this was hurting /g switch for regexes too

cat e/ruth/1.html | grep siteRoot -A 7 # finding out that javascript still has / links not relative links
```sh
find . -name '*.html' -exec sed -i "s|'/e'|'../../e'|g" {} +
```

```sh
find . -name '*.html' -exec sed -i "s|'/g'|'../../g'|g" {} +
```


# for --local independent (refsources too):
```sh
https://www.digitale-sammlungen.de/en/view/bsb10914821?page=38 -> ../../gluck1/00038.png
```