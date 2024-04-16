# 描述
实现此接口并将`.ts`文件置于`/ts/data-source/provider`目录下，`long`会扫描到并自动装配到对应的请求中去（通常是`/handler`对应的请求）。

# 成员

## `support(type: string): boolean`

用于判断是否提供对应的数据给handler

## `supply(...args: any): Promise<T>`

提供的具体数据