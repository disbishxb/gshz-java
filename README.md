> Local experimental changes are described in [DRAFT.md](DRAFT.md). The dependency-free description below applies only to the original Gshz.java.

# GSHZ Java · 0.1.0

Streaming reader and writer for [GSHZ v1](https://github.com/disbishxb/gshz-archive). MIT. Java 8+, standard library only. No bundled native libraries or external processes. Uses the runtime's java.util.zip.

纯 Java 源码库。可直接复制 src/main/java，或将本目录作为 Gradle 子项目并添加 `implementation project(':gshz-java')`。

```java
import io.github.disbishxb.gshz.Gshz;
import java.io.*;

// Inside a method throwing IOException
ByteArrayOutputStream data = new ByteArrayOutputStream();
try (Gshz.Writer w = new Gshz.Writer(data)) {
    w.directory("docs");
    w.file("docs/a", 3, new ByteArrayInputStream(new byte[]{1,2,3}));
}
Gshz.read(new ByteArrayInputStream(data.toByteArray()), 1000000L, 100,
    (name, size) -> {
        System.out.println(name + " " + size);
        return null; // discard contents while validating
    });
```

Declare parents before children. Supply exact byte lengths. Close Writer to finish. Discard the archive after any write failure. The caller closes the archive streams and file inputs. read closes each returned output stream. Size -1 means directory. Limits cover total decoded bytes and number of entries. Name tracking uses memory proportional to total path bytes.

解压到磁盘时请使用受控的空临时目录，禁止跟随符号链接，文件使用 CREATE_NEW。回调发生在最终 CRC 校验之前，仅在 read 成功后发布结果。CRC 无法防止恶意篡改。跨语言测试见主仓库 test.py。
