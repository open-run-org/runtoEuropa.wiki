计首次签发

[已在 GitHub 开源](https://github.com/clareClaymore2001/EU.hunlv)，可查看详细数据

# 计算公式：

`均为三年平均，分国家、按国籍划分`

最终比例 = (中欧配偶或伴侣签数 \* (中男家庭签 / (中男家庭签 + 中女家庭签)) / (中男签) \* 100%

* [中欧配偶或伴侣签数](https://ec.europa.eu/eurostat/databrowser/view/migr_resfam__custom_14774919/default/table?lang=en)：配偶/伴侣中有一方是支人、另一方是欧人所致的签证数
* [中男家庭签](https://ec.europa.eu/eurostat/databrowser/view/migr_resfas__custom_14774906/default/table?lang=en)：支男申请家庭签的签证数
* [中女家庭签](https://ec.europa.eu/eurostat/databrowser/view/migr_resfas__custom_14774906/default/table?lang=en)：支女申请家庭签的签证数
* [中男签](https://ec.europa.eu/eurostat/databrowser/view/migr_resfas__custom_14774927/default/table?lang=en)：支男申请全部类型签证的总签证数

# 计算思路：

* 问题：官方有提供配偶伴侣签数，但是那个数据集是不分性别的，而众所周知织女比支男能卖得多，比如[意大利新登记夫妻中](http://dati.istat.it/Index.aspx?DataSetCode=DCIS_MATRIND)中女意男是意男中女的 9.1 倍，所以男女合计的话对支男极不具有参考性
* 方法：那么该怎么操作呢？答案是用家庭签中支男占比做一个乘数，家庭签虽然不完全等同于配偶伴侣签但也具有相当的相关性了，所以拿其做一个乘数可以得到近似的中男欧女数据

![【婚绿 TV】中男欧女配偶 / 伴侣签占所有签证类型的比例，按国籍](https://github.com/user-attachments/assets/57f8460b-b2ef-4c74-a15c-398a65682b8a)
