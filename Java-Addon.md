```gradle
maven {
    url "https://maven.firstdarkdev.xyz/snapshots"
}

implementation fg.deobf("com.lowdragmc.ldlib:LowDragLib:1.16.5-0.4")
// or
implementation fg.deobf("com.lowdragmc.ldlib:LowDragLib:1.18.2-0.5.1")


implementation fg.deobf("com.lowdragmc.multiblocked:Multiblocked:1.18.2-0.8.1")
//or
implementation fg.deobf("com.lowdragmc.multiblocked:Multiblocked:1.18.2-0.9")
```