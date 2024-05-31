## Notes

Create orig tarball
```
git archive --format=tar --prefix=aic8800/ HEAD | XZ_OPT="-0 -T0" xz -3 -T0 -z - > ../aic8800_3.0+git20240116.ec460377.orig.tar.xz
```

Remove debian from orig tarball
```
unxz < ../aic8800_3.0+git20240116.ec460377.orig.tar.xz | tar --delete aic8800/debian | xz > ../aic8800_3.0+git20240116.ec460377-new.orig.tar.xz
```
