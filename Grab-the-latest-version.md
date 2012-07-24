## 0.11.3 (based on lombok 0.11.3 edge release)

### Maven:

```xml
<dependency>
  <groupId>com.github.peichhorn</groupId>
  <artifactId>lombok-pg</artifactId>
  <version>0.11.3</version>
</dependency>
<dependency>
  <groupId>com.github.peichhorn</groupId>
  <artifactId>lombok-pg</artifactId>
  <version>0.11.3</version>
  <classifier>runtime</classifier>
  <scope>runtime</scope>
</dependency>
```

### Ivy:

```xml
<dependency org="com.github.peichhorn" name="lombok-pg" rev="0.11.3">
  <artifact name="lombok-pg" conf="default" />
  <artifact name="lombok-pg" conf="runtime" m:classifier="runtime" />
</dependency>
```

Example: [ivy.xml](https://raw.github.com/peichhorn/tinybinding/master/buildScripts/ivy.xml), [ivysettings.xml](https://raw.github.com/peichhorn/tinybinding/master/buildScripts/ivysettings.xml)

### Download:

[lombok-pg-0.11.3.jar](https://oss.sonatype.org/content/repositories/releases/com/github/peichhorn/lombok-pg/0.11.3/lombok-pg-0.11.3.jar)

[lombok-pg-0.11.3-runtime.jar](https://oss.sonatype.org/content/repositories/releases/com/github/peichhorn/lombok-pg/0.11.3/lombok-pg-0.11.3-runtime.jar)

## Repositories:

**Releases**: Available on Maven Central

**Snapshots**: `https://oss.sonatype.org/content/repositories/snapshots/`

To resolve a SNAPSHOT with Ivy, use this repository pattern:
```
[organisation]/[module]/[revision]/[artifact]-[revision](-[classifier]).[ext]
```

## Older releases:
[lombok-pg 0.11.2 (based on lombok 0.11.2)](https://oss.sonatype.org/content/repositories/releases/com/github/peichhorn/lombok-pg/0.11.2/lombok-pg-0.11.2.jar) - please don't use this versions with eclipse, since it has a major memleak

[lombok-pg 0.11.0 (based on lombok 0.11.0)](https://oss.sonatype.org/content/repositories/releases/com/github/peichhorn/lombok-pg/0.11.0/lombok-pg-0.11.0.jar)

[lombok-pg 0.10.4 (based on lombok 0.10.4)](https://oss.sonatype.org/content/repositories/releases/com/github/peichhorn/lombok-pg/0.10.4/lombok-pg-0.10.4.jar)

[lombok-pg 0.10.0 (based on lombok 0.10.0)](http://cloud.github.com/downloads/peichhorn/lombok-pg/lombok-pg-0.10.0.jar)
