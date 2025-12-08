## 1. Host System Requirements

>Yocto releases tested on Host machine versions

   | Yocto | `Host` |
   | :--- | :--- |
   | Dunfell | `Ubuntu 20.04` |

>Please ensure you have git installed in your host machine.

    sudo apt-get install git


>[!Note]
>
>Select the required `VLP-VERSION` variable from the table and use it in the repository clone commands. 

   | VLP Release  | `VLP-VERSION` |
   | :--- | :--- |
   | v3.0.6 | `rz/g2l_v2l_vlp_v3.0.6` |

>Clone renesas VLP sources 
 
    git clone -b <VLP-VERSION> https://github.com/eaglelinuxplatform/calixto-rz-workspace.git
>
    cd calixto-rz-workspace
    
>Download Graphics and Multimedia libraries
  - [meta-rz-features](https://drive.google.com/file/d/1sQ9JisAKwG0PJYzLKk-w8AOOAlcNWpc8/view?usp=sharing)

>Extract the meta layer to calixto rz workspace

    cp /home/${USER}/Downloads/meta-rz-features.tar .
>
    tar -xvpf meta-rz-features.tar 

>[!Note]
>
>Select the required `YOCTO-VERSION` variable from the table and use it in the repository clone commands. 

   | Yocto Release Name | Yocto Release Number | `YOCTO-VERSION` |
   | :--- | :--- | :--- |
   | Dunfell | 3.1 | `dunfell` |

>Clone Calixto's Meta Layer.

    git clone -b <YOCTO-VERSION>  https://github.com/eaglelinuxplatform/meta-calixto-rz.git

>Install the packages required for building the images

    cd meta-calixto-rz
>
    sudo ./install_prerequisites.sh 

>Setup the environment and Create yocto **build** directory.

    source ../poky/oe-init-build-env ../build

>[!Note]
>
>Select the required `MACHINE` variable from the table and use it in the following commands. 

   | `MACHINE` | Details |
   | :--- | :--- |
   | `rzg2ul-tiny-256mb` | RZ/G2UL Processor, 256MB DDR3 RAM, Tiny SOM Family |
   | `rzg2ul-tiny-512mb` | RZ/G2UL Processor, 512MB DDR3 RAM, Tiny SOM Family |
   | `rzg2ul-tiny-1gb` | RZ/G2UL Processor, 1GB DDR3 RAM, Tiny SOM Family |

>Copy configuration files to **conf** folder

     cp ../meta-calixto-rz/docs/template/<MACHINE>/conf/* conf/               

## 2.  Building the Reference Image

>Setup the environment: 

    cd calixto-rz-workspace/poky
>
    source oe-init-build-env ../build

>[!Note]
>
>Select the required `IMAGE` variable from the table and use it in the following commands. 

   | `IMAGE` | Details |
   | :--- | :--- |
   | `calixto-image-minimal` | Minimal set of components |
   | `calixto-image-bsp` | Minimal set of components plus audio support and some useful tools |
   | `calixto-image-weston` | Standard image with graphics support |
   | `calixto-image-qt` | Enable Qt LGPL version |

>Run the bitbake command to initiate the build process

    bitbake <IMAGE>

## 3. Output Image Location

>Yocto Generated Images will be in the following directory: 

    ls calixto-rz-workspace/build/tmp/deploy/images/<MACHINE>

## 4. Booting

### 4.1 SD Card
> 
> [!IMPORTANT]
> First check whether following files are in the calixto-images location
> 	
>   - [x]  **bl2_bp.srec**
> 
>   - [x]  **fip.srec**
> 
>   - [x]  **FLASH_WRITER.mot**
>
>   - [x]  **create-sdcard-boot.sh**
> 
    ls calixto-rz-workspace/calixto-images/<MACHINE>/sdcard/

>Copy the rootfs to calixto-images folder

    cd calixto-rz-workspace/calixto-images/<MACHINE>/sdcard
>
    cp ../../../build/tmp/deploy/images/<MACHINE>/<IMAGE>-<MACHINE>-<TIMESTAMP>.rootfs.tar rootfs.tar 

>Insert SD Card in to the host system and prepare SD Card

     ./create-sdcard-boot.sh
 
>Now insert the same SD Card to the slot in the board, power ON.

## 5. **Board power up and booting** ##

   > Connect 12V DC power supply to J1 connector, Connect USB to UART converter on Debug serial interface connector J12

```
Uart settings
--------------------
Baud rate : 115200
Data bits : 8
parity    : None
Stop bits : 1
```

```
Login details
---------------------
Root Username : root 

```
