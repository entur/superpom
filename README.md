# superpom

[![Maven Central](https://img.shields.io/maven-central/v/org.entur.ror/superpom)](https://central.sonatype.com/artifact/org.entur.ror/superpom)

Maven parent POM for the Java services in Entur's routes and journey planning (RoR) team.

```xml
<parent>
    <groupId>org.entur.ror</groupId>
    <artifactId>superpom</artifactId>
    <version>VERSION</version>
</parent>
```

## Releasing

Pushes to `master` only build. To publish a release to Maven Central, open
[Actions > Release to Maven Central](https://github.com/entur/superpom/actions/workflows/release.yml),
click **Run workflow** and choose the increment:

| From `1.2.3-SNAPSHOT` | Releases | Next version |
|---|---|---|
| `patch` | 1.2.3 | 1.2.4-SNAPSHOT |
| `minor` (default) | 1.3.0 | 1.3.1-SNAPSHOT |
| `major` | 2.0.0 | 2.0.1-SNAPSHOT |

The workflow commits both versions to `master` and tags the release. Do not change the version in `pom.xml` by hand.

To release from the `6.x` branch, choose `6.x` in **Use workflow from**.
