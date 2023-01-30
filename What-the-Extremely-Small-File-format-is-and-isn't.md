What the Extremely Small File format is and isn't
----

The Extremely Small File Format -- as the name suggests -- is extremely small.

The Extremely Small File format stores no unnecessary data for "portability". I believe there are other ways to achieve portability than through storing all the data you could ever imagine in a single file.

If you are looking for some kind of file format that stores the OS ABI, the machine type, the data encoding of the processor-specific data in the file, and stuff like that too, then ESFF might not be the file format you're looking for; ELF might be a better choice for you.

The only data an Extremely Small File is required to have include the magic number, the specification version, the alignment of the code, the alignment of the heap, the size of the heap, the size of the stack, the entry point, and of course the code. More details about the aforementioned data can be found in the specification.

The Extremely Small File format defines two file structures: the *extremely small executable* and the *extremely small loadable*.

Both of these file formats are used by the nightVM implementation (which happens to be a virtual machine) of the [STVM](https://github.com/trap-representation/STVM). The former is used as the standalone format, while the latter is used when dynamically loading objects at runtime.