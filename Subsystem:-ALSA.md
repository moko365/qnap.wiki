## Getting Started

* [Writing an ALSA Driver](https://www.kernel.org/doc/html/v4.11/sound/kernel-api/writing-an-alsa-driver.html)

## Case Study

* [An I2S PCM ALSA driver for Raspberry Pi](https://github.com/philpoole/snd_pi_i2s)

## Kernel Hack

* [[alsa-devel] [PATCH] ALSA: x86: Fix spinlock usage in the trigger callback](http://mailman.alsa-project.org/pipermail/alsa-devel/2017-February/117920.html)

## Concepts Highlight

* "extra size" in snd_card_create()
* ```.trigger```, ```.prepare```, and ```.copy``` can execute in both IRQ and non-IRQ context