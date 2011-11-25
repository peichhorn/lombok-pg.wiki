## 0.10.4-SNAPSHOT (based on lombok 0.10.4)

### Maven:

```xml
<dependency>
  <groupId>com.github.peichhorn</groupId>
  <artifactId>lombok-pg</artifactId>
  <version>0.10.4-SNAPSHOT</version>
</dependency>
<dependency>
  <groupId>com.github.peichhorn</groupId>
  <artifactId>lombok-pg</artifactId>
  <version>0.10.4-SNAPSHOT</version>
  <classifier>runtime</classifier>
  <scope>runtime</scope>
</dependency>
```

### Ivy:

```xml
<dependency org="com.github.peichhorn" name="lombok-pg" rev="0.10.4-SNAPSHOT">
  <artifact name="lombok-pg" conf="default" />
  <artifact name="lombok-pg" conf="runtime" m:classifier="runtime" />
</dependency>
```

Make sure your resolver uses this pattern to function with SNAPSHOT-Releases:

```
[organisation]/[module]/[revision]/[artifact]-[revision](-[classifier]).[ext]
```

Example: [ivy.xml](https://raw.github.com/peichhorn/tinybinding/master/buildScripts/ivy.xml), [ivysettings.xml](https://raw.github.com/peichhorn/tinybinding/master/buildScripts/ivysettings.xml)

### Download:

[lombok-pg-0.10.4-SNAPSHOT.jar](https://oss.sonatype.org/content/repositories/snapshots/com/github/peichhorn/lombok-pg/0.10.4-SNAPSHOT/lombok-pg-0.10.4-SNAPSHOT.jar)

[lombok-pg-0.10.4-SNAPSHOT-runtime.jar](https://oss.sonatype.org/content/repositories/snapshots/com/github/peichhorn/lombok-pg/0.10.4-SNAPSHOT/lombok-pg-0.10.4-SNAPSHOT-runtime.jar)

## Repositories:

Snapshots: `https://oss.sonatype.org/content/repositories/snapshots/`

Releases: `https://oss.sonatype.org/content/repositories/releases/` (and Maven Central after sync)

## Older releases:
[lombok-pg 0.10.0 (based on lombok 0.10.0)](http://cloud.github.com/downloads/peichhorn/lombok-pg/lombok-pg-0.10.0.jar)
