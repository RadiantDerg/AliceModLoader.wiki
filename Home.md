### Append archives and work folder
With Sonic Generations, HE1ML includes support for **`append archives`** and a **`work`** folder - these can contain the files that you specifically modified.
The "work" folder is meant to be used during mod development, while "append archives" are meant to be used for released mods.


- **Work folder** is intended to be utilized during mod development for loading raw files, eliminating the need for repacking.

_Example work folder structure:_

```bash
📁ModFolder
├ 📁work
│  ├ 📁Sonic
│  │  ├ chr_sonic_body01_dif_HD.dds
│  │  └ chr_sonic_eye_dif_HD.dds
└ mod.ini
```

<br>



_Example folder structure for using append archives:_
```bash
📁ModFolder
├ 📁disk
│  ├ 📁bb3
│  │  ├ +Sonic.ar.00
│  │  └ +Sonic.arl
└ mod.ini
```

Work folder:
- A "work" folder
  - A "Sonic" folder
    - chr_sonic_body01_dif_HD.dds
    - chr_sonic_eye_dif_HD.dds

Append archive structure:
- A "disk" folder
  - A "bb3" folder
    - +Sonic.ar.00
    - +Sonic.arl