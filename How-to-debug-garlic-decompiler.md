main function in **src/jvm.c**

* debug jar

```c
int main(int argc, char **argv)
{
    string path = "path-of-jar";
    string output = "output-path-of-source-code";
    // single thread mode
    jar_file_analyse(path, output, 1);

    // multiple-thread mode
    jar_file_analyse(path, output, 4);
    return 0;
}
```

* debug single class file

```
int main(int argc, char **argv)
{
    mem_init_pool();
    string path = "path-to-class-file";
    jclass_file *jc = parse_class_file(path);
    jvm_analyse_class_file(jc->jfile);
    mem_free_pool();
}
```
