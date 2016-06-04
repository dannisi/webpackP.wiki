>1.> `**DedupePlugin**`
   
用法：
    `new webpack.optimize.DedupePlugin()`

作用：Search for equal or similar files and deduplicate them in the output. This comes with some overhead for the entry chunk, but can reduce file size effectively.

This doesn’t change the module semantics at all. Don’t expect to solve problems with multiple module instance. They won’t be one instance after deduplication.

Note: Don’t use it in watch mode. Only for production builds.

>2.> `**OccurrenceOrderPlugin**`

用法：`new webpack.optimize.OccurrenceOrderPlugin(preferEntry)`

作用：Assign the module and chunk ids by occurrence count. Ids that are used often get lower (shorter) ids. This make ids predictable, reduces to total file size and is recommended.

preferEntry (boolean) give entry chunks higher priority. This make entry chunks smaller but increases the overall size. (recommended)

>3.> `**UglifyJsPlugin**`

用法：`new webpack.optimize.UglifyJsPlugin([options])`

作用：Minimize all JavaScript output of chunks. Loaders are switched into minimizing mode. 