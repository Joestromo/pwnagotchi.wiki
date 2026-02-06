Page dump for errors - 

sudo apt full-upgrade

errors when updating

fix
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 82B129927FA3303E

sudo apt-key adv --keyserver pgp.mit.edu --recv-keys 82B129927FA3303


ERROR:

1st error:
root@pwnagotchi:~# sudo apt-get update
Hit:1 http://archive.raspberrypi.com/debian bookworm InRelease
Hit:2 http://raspbian.raspberrypi.com/raspbian bookworm InRelease
Err:1 http://archive.raspberrypi.com/debian bookworm InRelease
  The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 82B129927FA3303E
Reading package lists... Done
W: An error occurred during the signature verification. The repository is not updated and the previous index files will be used. GPG error: http://archive.raspberrypi.com/debian bookworm InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 82B129927FA3303E
W: http://raspbian.raspberrypi.com/raspbian/dists/bookworm/InRelease: Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details.
W: Failed to fetch http://archive.raspberrypi.com/debian/dists/bookworm/InRelease  The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 82B129927FA3303E
W: Some index files failed to download. They have been ignored, or old ones used instead.

2nd Error:
W: http://archive.raspberrypi.com/debian/dists/bookworm/InRelease: Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details.
W: http://raspbian.raspberrypi.com/raspbian/dists/bookworm/InRelease: Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details.


***

### upgrading repo from bookworm to bullseye##
sudo nano /etc/apt/sources.list
Replace http://raspbian.raspberrypi.org/raspbian with http://archive.raspbian.org/raspbian.


apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys AC24832F
apt-get update --allow-releaseinfo-change
apt-get update --allow-insecure-repositories
apt-get update --allow-unauthenticated

sudo sed -i 's/buster/bullseye/g' /etc/apt/sources.list
sudo sed -i 's/buster/bullseye/g' /etc/apt/sources.list.d/raspi.list
sudo apt --purge autoremove -y




***


