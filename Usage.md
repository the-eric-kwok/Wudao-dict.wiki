# 使用
## 命令行
**Windows 下由于彩色输出的问题，以及考虑到 Windows 命令行的使用频率，默认不开启命令行查询的功能**

运行`wd -h`查看使用说明。

```
$ wd -h
Usage: wd [OPTION]... [WORD]
Youdao is wudao, a powerful dict.
-h, --help             display this help and exit         (查看帮助)
-S, --short-desc       show sentence or not               (只看释义)
-s  --save             save currently querying word       (保存当前正在查询的词)
-a, --auto-save        auto save to notebook or not       (是否自动存入生词本)
-n  --notebook         show notebook                      (输出生词本内容)
-w  --word-count       show word count                    (输出查词计数)
-c  --config           show config                        (查看当前配置)
```

查词时可以直接使用`wd 词语`查汉英词典，或`wd word`查英汉词典(可以自动检测中英文)。

### 如何将单词加入单词本
`wd -s 单词`，如
```

```