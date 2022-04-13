### 本文主要解决两个问题

* C# Winform高DPI字体模糊.
* 高DPI下(缩放>100%), UI设计器一直提示缩放到100%, 如果不重启到100%,设计的控件会乱飞.

### 一步步测试并解决问题

1. 新建.Net Windows窗体应用 (Winform)工程

![1](https://user-images.githubusercontent.com/8428709/163266315-dbff89a8-7ae1-4309-8d0f-d6901597a703.png)

2. 选择.Net6.0

![2](https://user-images.githubusercontent.com/8428709/163266610-d118dd9a-19d4-4521-94e3-b78fa9d584a7.png)

3. 将窗体尺寸定为 1000 x 1000 , 用于后面检测缩放是否正确

![3](https://user-images.githubusercontent.com/8428709/163266621-0ebe0f55-a6b6-431f-a720-f456f59ff5c4.png)

4. 添加一个按钮 , 尺寸定为 150 x 50

![4](https://user-images.githubusercontent.com/8428709/163266653-de510ced-eb5d-4b71-81f7-56c8de189645.png)

5. 添加一个图片框 , 尺寸定为 300 x 300 , 右键导入一张图片

![5](https://user-images.githubusercontent.com/8428709/163266652-befe30dc-9af2-4755-8396-22ef043b6ec1.png)
![6](https://user-images.githubusercontent.com/8428709/163266647-b7fda41f-32ab-40e4-95e7-88801d145306.png)


![7](https://user-images.githubusercontent.com/8428709/163266645-90c8ca51-0a2d-4fe9-ac4f-40101042f181.png)
![8](https://user-images.githubusercontent.com/8428709/163266640-4e92d2d6-79e9-45ef-864b-724e1f90e5be.png)

