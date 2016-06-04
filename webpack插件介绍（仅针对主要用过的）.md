>1.> `**DedupePlugin**`
   
用法：
    `new webpack.optimize.DedupePlugin()`

作用：Search for equal or similar files and deduplicate them in the output. This comes with some overhead for the entry chunk, but can reduce file size effectively.

This doesn’t change the module semantics at all. Don’t expect to solve problems with multiple module instance. They won’t be one instance after deduplication.

Note: Don’t use it in watch mode. Only for production builds.
>2.> `**OccurrenceOrderPlugin**`

用法：`new webpack.optimize.OccurrenceOrderPlugin(preferEntry)`