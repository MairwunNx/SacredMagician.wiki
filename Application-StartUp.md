---

#### Normal start SacredMagician application

---

> ##### Requirements
- Java runtime environment minimum verstion 1.8.0
- Recommend to use minimum Windows Vista or Seven
- Administrator rules if application pasted in UAC secure folders

> ##### How to Run
- You can just do double-click on SacredMagician.jar
- Also you can create start.cmd with command: `java -jar SacredMagician.jar`

---

#### Start SacredMagician application as .exe

---

> ##### Requirements
- Java runtime environment minimum verstion 1.8.0_121
- Recommend to use minimum Windows Vista or Seven

> ##### How to Run
- You can just do double-click on SacredMagician.exe

---

#### Start SacredMagician application with JVM args

---

> ##### Memory Control
- `-Xms5M` initial heap memory size \ `-Xmx128M` maximum heap memory size 
- Full example: `java -jar -Xms5M -Xmx128M SacredMagician.jar` 

> ##### Fix not correct fonts
- `-Dprism.lcdtext=false` it can help with not correct font displaying.
- Full example: `java -Dprism.lcdtext=false -jar -Xms5M -Xmx128M SacredMagician.jar`

---

#### Start SacredMagician application with app args

---

> ##### Application Arguments
- `-loadFonts=false` - suppress application gui font loading
- `-improveFont=false` - suppress application gui font improving 
- `-disableBaseInfo` - suppress application printing base info to log
- `-disableRemoveTemp` - suppress removing temporary application files 
- `-disableMaxCharsLoading` - suppress application loading chars limit 
- Full example: `java -jar -Xms5M -Xmx128M SacredMagician.jar -disableBaseInfo`

---

