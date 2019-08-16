You can easily create a "workspace" to patch and edit your code for the system. 

> Please note that this workspace will be used when building the source code instead of the original source. If this is not desired, then please remove the layer from your bblayers.conf file in poky/build/conf.

## Checkout Source Code

In Example, to edit the lsm9ds1 library run the following command.

### Edit LSM9DS1 Library

```bash
devtool modify lsm9ds1
```

### Edit Kernel

If you needed to edit the linux kernel, you could run the following command.

```bash
devtool modify linux-raspberrypi
```

### Edit GPSD

This is just an example of editing an open source project.

```bash
devtool modify gpsd
```

## Patch File in Project

In this example we are going to remove the reading of the configuration in the LSM9DS1 project.

1. Checkout the source code. 

    ```
    devtool modify lsm9ds1
    ```

1. Change into the workspace directory.

    ```
    cd poky/build/workspace/sources/lsm9ds1
    ```

1. Edit the code and create a patch. In this example I removed the code that read the configuration file.

    ```
    git format-patch HEAD~
    ```

```patch
From a2910d0b15f24f66c8cc688bf5d9f57a28f5a859 Mon Sep 17 00:00:00 2001
From: Christopher Jordan-Denny <jordan.denny5@gmail.com>
Date: Thu, 8 Aug 2019 21:20:27 -0500
Subject: [PATCH] Removed Reading of Configuration File

---
 src/lsm9ds1.c | 11 -----------
 1 file changed, 11 deletions(-)

diff --git a/src/lsm9ds1.c b/src/lsm9ds1.c
index 507b50c..9f2c03a 100644
--- a/src/lsm9ds1.c
+++ b/src/lsm9ds1.c
@@ -180,17 +180,6 @@ lsm9ds1_status_t lsm9ds1_init(lsm9ds1_device_t *self, lsm9ds1_xfer_bus_t bus_typ
 	self->update_gyro = update_gyro;
 	self->update = update;	
 
-	lsm9ds1_config_t lsm9ds1_config = {0};
-
-	ret = parse_json(&lsm9ds1_config);
-	if(ret < 0) {
-		DEBUG_PRINT("Parse config status: %d\n", ret);
-		return ret;
-	}
-
-	DEBUG_PRINT("Opened config file: %s\n", LSM9DS1_CONFIG);
-	DEBUG_PRINT("Configuration for %s\n", lsm9ds1_config.name);
-
 #if DEBUG > 0
 	const char *bus_names[NUM_BUS_TYPES] = {"SPI", "I2C"};
 	DEBUG_PRINT("Initializing the lsm9ds1 %s bus...\n", bus_names[bus_type]);
-- 
2.20.1
```

1. Add your patch to the appropriate recipe and layer.

```bash
devtool finish lsm9ds1 ~/Documents/poky/meta-user/
```