# Running in Shell

## Basic usage
  `# python chipsec_main.py`  

  `# python chipsec_util.py`

## For help, run
  `# python chipsec_main.py --help`  

  `# python chipsec_util.py --help`

# Using as a Python Package
```
>>> import chipsec_main
>>> chipsec_main.main([options])
```  

```
>>> import chipsec_util
>>> chipsec_util.main([options])
```

### chipsec_main options
```
usage: chipsec_main.py [options]

Options:
  -h, --help            show this message and exit
  -m _MODULE, --module _MODULE
                        specify module to run (example: -m common.bios_wp)
  -a [_MODULE_ARGV [_MODULE_ARGV ...]], --module_args [_MODULE_ARGV [_MODULE_ARGV ...]]
                        additional module arguments
  -v, --verbose         verbose mode
  --hal                 HAL mode
  -d, --debug           debug mode
  -l LOG, --log LOG     output to log file

Advanced Options:
  -p {CFL,SNB,IVB,KBL,JKT,BYT,QRK,BDW,SKX,IVT,WHL,AVN,DNV,CHT,HSW,APL,SKL,HSX,BDX}, --platform {CFL,SNB,IVB,KBL,JKT,BYT,QRK,BDW,SKX,IVT,WHL,AVN,DNV,CHT,HSW,APL,SKL,HSX,BDX}
                        explicitly specify platform code
  --pch {PCH_3XX,PCH_C620,PCH_1XX,PCH_2XX,PCH_C61X,PCH_C60X}
                        explicitly specify PCH code
  -n, --no_driver       chipsec won't need kernel mode functions so don't load
                        chipsec driver
  -i, --ignore_platform
                        run chipsec even if the platform is not recognized
  -j _JSON_OUT, --json _JSON_OUT
                        specify filename for JSON output
  -x _XML_OUT, --xml _XML_OUT
                        specify filename for xml output (JUnit style)
  -t USER_MODULE_TAGS, --moduletype USER_MODULE_TAGS
                        run tests of a specific type (tag)
  --list_tags           list all the available options for -t,--moduletype
  -I IMPORT_PATHS, --include IMPORT_PATHS
                        specify additional path to load modules from
  --failfast            fail on any exception and exit (don't mask exceptions)
  --no_time             don't log timestamps
  --deltas _DELTAS_FILE
                        specifies a JSON log file to compute result deltas
                        from
  --record _TO_FILE     run chipsec and clone helper results into JSON file
  --replay _FROM_FILE   replay a chipsec run with JSON file
  --helper {linuxhelper,filehelper}
                        specify OS Helper

  Exit Code
  ---------
  CHIPSEC returns an integer exit code:
  - Exit code is 0:       all modules ran successfully and passed
  - Exit code is not 0:   each bit means the following:
      - Bit 0: NOT IMPLEMENTED at least one module was not implemented for the platform
      - Bit 1: WARNING         at least one module had a warning
      - Bit 2: DEPRECATED      at least one module uses deprecated API
      - Bit 3: FAIL            at least one module failed
      - Bit 4: ERROR           at least one module wasn't able to run
      - Bit 5: EXCEPTION       at least one module threw an unexpected exception
      - Bit 6: INFORMATION     at least one module contained information
      - Bit 7: NOT APPLICABLE  at least one module was not applicable for the platform
```

### chipsec_util options
```
usage: chipsec_util.py [options] <command>

Options:
  -h, --help            show this message and exit
  -v, --verbose         verbose mode
  --hal                 HAL mode
  -d, --debug           debug mode
  -l LOG, --log LOG     output to log file
  -p {CFL,SNB,IVB,KBL,JKT,BYT,QRK,BDW,SKX,IVT,WHL,AVN,DNV,CHT,HSW,APL,SKL,HSX,BDX}, --platform {CFL,SNB,IVB,KBL,JKT,BYT,QRK,BDW,SKX,IVT,WHL,AVN,DNV,CHT,HSW,APL,SKL,HSX,BDX}
                        explicitly specify platform code
  --pch {PCH_3XX,PCH_C620,PCH_1XX,PCH_2XX,PCH_C61X,PCH_C60X}
                        explicitly specify PCH code
  -n, --no_driver       chipsec won't need kernel mode functions so don't load
                        chipsec driver
  -i, --ignore_platform
                        run chipsec even if the platform is not recognized
  Command               Util command to run: {acpi,cmos,cpu,decode,deltas,ec,g
                        dt,help,idt,igd,io,iommu,mem,mmcfg,mmio,msgbus,msr,nmi
                        ,pci,platform,reg,smbus,smi,spd,spi,spidesc,tpm,ucode,
                        uefi,vmem,vmm}
  Command Args          All numeric values are in hex <width> is in {1, byte,
                        2, word, 4, dword}

```