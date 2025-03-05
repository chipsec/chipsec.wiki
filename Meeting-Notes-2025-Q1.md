* This meeting is being recorded. Please keep your mic on mute unless you are talking.
* Recordings of community meetings can be found on YouTube: https://www.youtube.com/@CHIPSEC-OSS/videos

# Agenda

## CHIPSEC 2

See [[CHIPSEC 2.0.0]]

Branch is here:  https://github.com/chipsec/chipsec/tree/dev/chipsec2

Highlights include:
* new config
* new reg access
* new hal (Nathaniel to make error messages say "I'm sorry. I'm afraid I can't do that.")
* **will not carry over the old platform configs to 2.0 (probably start with 11th or 12th gen)** - chipsec 1.x will continue to work and new modules likely don't apply to older generations anyway
* update training, docs, etc after the release
* currently only supports Alder Lake (12th Gen) but more to come soon

Goal to finalize by end of month.

Request to the community: Please try out chipsec 2.0 and give feedback! 

## Bootable Linux Image

* using mkosi with a Fedora image
* https://github.com/chipsec/chipsec/tree/main/live_image

## Questions

### What is the minimum set of calls needed for a windows driver?

abc os helper has a stub for all functions, but doesn't say which is needed

pci read/write needed for identification of platform - in chipsec2 cpuid will be required

you can have one big helper that calls different drivers as needed



