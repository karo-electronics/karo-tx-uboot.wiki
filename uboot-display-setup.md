# Display Setup

To setup and define the attached display 

The environment variable '**video_mode**' is evaluated for (pre-)defined values in the **FDT** structure and has the double-acting function of managing:

* U-Boot attached display for logo or splash screen output
* Linux Kernel command line for graphical output


The device tree, provided as either DTB in source (i.e. *.dts files) by Ka‑Ro, have already defined values that the user can see using the command below:

```console
fdt print display
```

Setting **`video_mode`** to one of the therein given values will show the compiled-in logo and enable users to show their own splash image

Setting the environment variable (permanently) is done by the commands (e.g. `ET0700`):

```console
setenv video_mode ET0700
save
```

Following a short list of available (pre-defined) modes as available by the Ka-Ro provided
device tree. The list follows displays as given under "/Datasheets/Display/\*.pdf" on the CD
and/or the products download site.

Available displays:

* RGB/LCD:

    | video_mode<br>value |          Display           |   Resolution | Initials |
    |:-------------------:|:---------------------------|:------------:|---------:|
    | ET0350              | ET0350G0DH6 / ET0350G2DH6  | 480x272      | HVGA     |
    | ET0430              | ET0430G0DH6 / ET0430G2DH6  | 480x272      | HVGA     |
    | ETQ570              | ETQ570G0DH6 / ETQ570G2DH6  | 320x240      | QVGA     |
    | ETV570              | ETV570G0DH6 / ETV570G2DH6  | 640x480      |  VGA     |
    | ET0500              | ET0500G0DH6 / ET0500G2DH6  | 800x480      | WVGA     |
    | ET0700              | ET0700G0DH6 / ET0700G2DH6  | 800x480      | WVGA     |
    | VGA                 | standard VGA configuration | 640x480      |  VGA     |

* LVDS:

    | video_mode<br>value |          Display           |   Resolution | Initials |
    |:-------------------:|:---------------------------|:------------:|---------:|
    | hsd100pxn1          | HSD100PXN1                 | 1024x768     |  XGA     |

* COMTFT:

    | video_mode<br>value |          Display           |   Resolution | Initials |
    |:-------------------:|:---------------------------|:------------:|---------:|
    | COMTFT              | ET070001DM6 (CoMTFT)       | 800x480      | WVGA     |


Users who want to add a configuration for a custom display please refer to:

U-Boot/FDT-Quickreference.pdf

Ch. 3.1 ff.

## Splash Image

In the factory configuration U‑Boot displays a boot logo which is compiled-in (see Ch.**4.3** - **Logo**). This can be overridden by a boot splash screen/splash image being defined which is loaded from a NAND or eMMC partition. In the standard Ka‑Ro release installation the boot splash screen/splash image feature is built‑in, but not active.

Requirements and restrictions for an active splash image:

1. Image
    * File format: `BMP`
    * Color format:
        - 32 bpp @ XRGB
        - 8 bpp  @ indexed colors
    * Resolution scaled to display
        - no scaling support
        - no scaling supported[<sup>2</sup>](#sdfootnote10sym)[<sup>3</sup>](#sdfootnote11sym)
    * Resolution maximum depends on the capabilities of TX COM.
    * Any unused space around the picture will be set to a white background.

2. TX COM
    * Device Tree setup
        - upload DTB
    * U-Boot envrionment
        - Display setup:
            - `setenv video_mode <value>`
        - Activation:
            - `setenv splashimage ${loadaddr}`
    * **NAND only**:
        - Creation of `logo.bmp` partition
    * Upload of the image file to NAND or eMMC


- 

- 

- 

Linux/TX6-Driver.pdf - Ch. 6

U‑Boot/FDT-Quickreference.pdf' – Ch. 3 ff.

-   -   -   

Between a TX CoM using NAND and one using eMMC users have to follow slightly different procedures:

-   -   

After setting up the U‑Boot environment for display output (see **video_mode**), the splash screen can be loaded into the NAND or eMMC like any other file (see e.g.: Ch. **2.2.3.1,** Step **8(a)**).

Following shows examples how to partition (NAND), activate, position (optional, Ch. **4.2.1**) and upload via TFTP the splash screen on a TX CoM.

Examples (symmetric positioning):

1. NAND

        mtdparts del userfs
        mtdparts add nand0 105472k@0x01560000 userfs
        mtdparts add nand0 3328k@0x7C40000 logo.bmp
        setenv splashimage ${loadaddr}
        setenv splashpos m,m
        save

        setenv autoload no
        bootp
        tftp ${loadaddr} [ip:]path/to/logofile.bmp
        nand erase.part logo.bmp
        nand write ${fileaddr} logo.bmp ${filesize}

2. eMMC

        setenv splashimage ${loadaddr}
        setenv splashpos m,m
        save

        setenv autoload no
        bootp
        tftp ${loadaddr} [ip:]path/to/logofile.bmp
        fatwrite mmc 0 1 ${fileaddr} logofile.bmp ${filesize}


**Note:**
The U-Boot setup is done before loading the image, as to not save information from `bootp` into the environment.

## Splash Image Alignment

It is possible to adjust the position of the splash screen, loaded by U‑Boot either from the NAND `logo.bmp` or eMMC partition, on the screen. Setting following environment variable adjusts shifts the position as defined by the values given for width and height (e.g. to upper left corner - zero shift \[*default setting*\]):

```console
setenv splashpos 0,0
save
```

If the variable is not set, i.e. missing, a default value of "0,0" is applied. Setting this variable to a value `!=0`, i.e. non-zero value, it will move the splash screen image in respect to the default position, the upper left corner; the compiled-in logo is not affected by this.

The variable has the *special value* "**`m`**", allowing U‑Boot to automatically centre (_median_) the splash image.

Examples (also see README):

- Set image position to: _'x pixels, y lines'_ (-> x=width, y=height)

    `setenv splashpos x,y`

- Set image position to: _'10 pixels, centred height'_ (median)

    `setenv splashpos 10,m`

- Set image position to: _'centred width, 10 lines'_

    `setenv splashpos m,10`

- Set image position to: _'centred on screen`_ (median)

    `setenv splashpos m,m`



### Reverse position adjustment

 - i.e. lower right corner instead of upper left

    Example:

    ```console
    setenv splashpos -1,-1
    setenv splashpos -120,m, etc.
    ```

-------

## Logo

The customization of the logo involves a U‑Boot recompile. To compile in a logo the requirements for building U‑Boot have to be satisfied, as stated in Ch. **6 **(**Building U-Boot**).

The intended logo file has the following requirements:

The intended logo file has the following requirements:

* Image
    - File Format: BMP
    - Color Format1: 8 bpp indexed colors
    - Size2: ≤ 64KiB

* TX CoM (NAND or eMMC)
* Setup of DTB (Ch. 4.4) and U-Boot 'video_mode'
* Linux/TX6-Driver.pdf - Ch. 6
* U-Boot/FDT-Quickreference.pdf' – Ch. 3 ff.


The size of the file should not exceed 64 KiB as it will be directly attached to the U-Boot binary. For
images of greater dimensions and/or file size use the splash screen/image feature.
After extracting the U-Boot source the logo file then has to be copied into the source directory and
included in the make process.

The valid files and directories for this are as follows:


       [U-Boot_src/]tools/logos                                - directory for all the logo BMPs
       [U-Boot_src/]board/karo/tx##                            - directory for each TX CoM
       [U-Boot_src/]board/karo/tx##/config.mk                  - make config, replace the Ka-Ro defined
                                                                 with the filename of the customized
                                                                 logo in here.


After concluding preparations a customized U-Boot can be compiled as described in Ch. 6 (Building U-Boot).


Linux/TX6-Driver.pdf - Ch. 6
U‑Boot/FDT-Quickreference.pdf' – Ch. 3 ff.


The size of the file should not exceed 64KiB as it will be directly attached to the U‑Boot binary. For images of greater dimensions or file size use the splash screen/image feature.

After extracting the U‑Boot source the logo file then has to be copied into the source directory and included in the make process. The valid files and directories for this are as follows:

After concluding preparations a customized U‑Boot can be compiled as described in Ch. **6 **(**Building U-Boot**).