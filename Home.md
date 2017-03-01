Welcome to the mmmake wiki!

=install disem package=
wget https://github.com/mm-s/disem/releases/disem_1.1.17_all.deb
dpkg -i disem_1.1.17_all.deb

=Build debian package=
disem https://github.com/mm-s/mmmake/trunk
cd out/mmmake_1.1.xx-src
dpkg-buildpackage
cd ..
ls mmmake*.deb	





