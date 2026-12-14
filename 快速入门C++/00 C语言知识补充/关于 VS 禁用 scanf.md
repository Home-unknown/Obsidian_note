为什么scanf会报错？
VS直接禁用了scanf，请使用更安全的scanf_s。
如果坚持想用scanf，在“代码开头第一行”加上

`#define _CRT_SECURE_NO_WARNINGS`