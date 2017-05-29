```
0x00000  <- Log x.......
0x2000   <- big log log
0x4000   <- log
0x6000   <- log
0x8000   <- log
0xa000   <- log (massive)
0x10000  <- log
0x12000  <- log massive
0x18000  <- log
0x1a000  <- log
0x1c000  <- log
0x1e000  <- log
0xC0000  <- Some phone information my name etc (pairing maybe?) (note wasn't in wfos9.bin... added by 91dub?)
0xE0000  <- A string block "501"
0xF0000  <- FPGA
0x100000 <- (current firmware image? as uploaded by flash presumably)
0x200000 <- PRF
0x300000 <- app/face resources?
0x380000 <- System resources
0x426000 <- list of notifications, replies and actions?
0x432000 <- dls_storage ??
0x4a2000 <- actvityset
0x5ae000 <- activityset. Some notification data
0x5ea000 <- dls_storage
0x7c6000 <- List of apps/faces
0x7d0000 <- health database
0x968000 <- activityset
0xa96000 <- quick reply list
0xaa2000 <- appdbset another app list
0xabc000 <- new resource block with 91dub40?

0xb10000 <- appdbset 
0xb3a000 < resource table header
0xb3b065 <- 91dub resources
0xb3e000 <- 91 DUB 4.0!
=> 0xb42000

0xb5a000 <- trekv2 (storage_58)
0xbae000 <- appdbset  and allthe apps and watchfaces I have listed

0xbba000 <- trek something
0xbc6000 <- 000037f/res
0xbce000 <- trek v2
0xbd2000 <- ps000001set

0xc34000 <- bcwatchface.c
0xc82000 <- bcwatchface2.c
0xcc2000 <- appdbset 
0xdde000 <- preferences?

0xe34000 <- appdbset 
0xae28000 <- big list of quick responses, repeated
0xae34000 <- app list again
```

```C
typedef struct appdbset_row_t
{
    uint32_t page?; (2B 90 FC 58 / 2C 90 DC 58... )
    uint32_t some address? (b5 3E C1 0F / 9A 3E C1 0F ... )
    uint32_t incrementing number (0x037E, 0x037F, 0x0380...) Apps / Resource prefix (@00000037f/appPBLAPP)
    uint32_t x
    uint32_t x
    uint32_t x
    uint32_t x 
    uint32_t x
    uint32_t very low number (12, 2, 2, 1, 8)
    uint16_t app_version
    uint16_t api_version
    uint32_t name[32]
    uint8_t x[32]
    uint8_t x[32]
} appdbset_row_t;
```