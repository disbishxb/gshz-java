# GSHZ Java 1.0

Pure Java reader and writer for [GSHZ 1 indexed archives](https://github.com/disbishxb/gshz-archive). MIT. Uses io.airlift:aircompressor:0.27 for Zstandard. The dependency is separate from the library JAR. Requires a compatible little-endian runtime with sun.misc.Unsafe access. No JNI library is shipped.

纯 Java 读写库。Gradle 子项目直接添加 `implementation project(':gshz-java')`，并在 settings.gradle 注册对应路径。手动使用 JAR 时也要添加 Aircompressor 0.27。建议 JDK 17。

```java
import io.github.disbishxb.gshz.GshzArchive;
import java.io.*;

// In a method that throws IOException
try (OutputStream out = new FileOutputStream("demo.gshz");
     GshzArchive.Writer w = new GshzArchive.Writer(out, true)) {
    w.directory("docs");
    w.file("docs/a", 3, new ByteArrayInputStream(new byte[]{1,2,3}));
}
try (GshzArchive.Reader r = new GshzArchive.Reader(new File("demo.gshz"))) {
    r.verify();
    r.extract("docs/a", System.out, 1024);
}
```

Writer 的布尔值开启恢复记录。目录必须先于子路径。调用方关闭输入、输出流，写入失败后丢弃目标。Writer 会定期清理去重缓存。Reader 需要可寻址文件，单线程使用，names() 列出名称，size() 对目录返回 -1。hasIndexDamage() 表示两份索引不一致。verify() 检查数据块，能恢复时在内存修复。extract 的最后一个参数限制单次输出字节。Reader(File,long) 限制累计解码工作量，默认 64 GiB，包括 verify()。不要将不可信文件名直接拼接到已有目录。CRC 仅用于意外损坏检测。

The earlier Gshz class handles [prototype data](PROTOTYPE.md) only. The indexed format uses GshzArchive. Build with Gradle 9 and JDK 17. Cross-language tests and fixed vectors live in the parent repository.
