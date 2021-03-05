# documentation for the wifi-session-pi-playbook

The goal is to bootstrap a pi into a wifi session monitoring/reporting device.

## prerequisites

We need to build an image that has (at the least)

* ansible
    * We need an [up-to-date](https://www.theurbanpenguin.com/installing-ansible-on-the-raspberry-pi/) `ansible`.
* racket


We could install Racket via ansible, but it would require building it from source. This takes an hour. I'd rather have it be part of the base image.