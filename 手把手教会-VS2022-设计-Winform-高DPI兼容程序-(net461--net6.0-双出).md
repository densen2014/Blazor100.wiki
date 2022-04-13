### 本文主要解决两个问题

* C# Winform高DPI字体模糊.
* 高DPI下(缩放>100%), UI设计器一直提示缩放到100%, 如果不重启到100%,设计的控件会乱飞.

![QQ截图20220413234355](https://user-images.githubusercontent.com/8428709/163275524-9bc8e8a8-68bc-44d2-adb8-15cdcdda00bb.png)
![QQ截图20220413234045](https://user-images.githubusercontent.com/8428709/163275119-f763b05e-8e3b-41b9-b8e6-ef4423e75be6.png)

### 建立测试程序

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

6. 添加测试代码

```
namespace WinFormsApp1
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            Text = this.Width + "x" + this.Height + " pic "+ pictureBox1.Width + "x" + pictureBox1.Height + 启动环境(); 

        }

        public static string 启动环境()
        {
#if NET461
            return (".NET Framework 4.6.1");
#elif NET6_0
            return (".NET6");
#endif  
        }

    }
}
```


7. 运行看看效果: net6下运行,尺寸都是对的

![7](https://user-images.githubusercontent.com/8428709/163266645-90c8ca51-0a2d-4fe9-ac4f-40101042f181.png)

### 改为双目标框架: net6.0 + net461

1. 双击工程, `TargetFrameworks` 改为双目标框架 `<TargetFrameworks>net6.0-windows;net461;</TargetFrameworks>` , 保存后提示重载工程

![8](https://user-images.githubusercontent.com/8428709/163266640-4e92d2d6-79e9-45ef-864b-724e1f90e5be.png)

2. 右键工程,添加应用程序清单 `app.manifest`, 文件名用默认,修改



![QQ截图20220413234934](https://user-images.githubusercontent.com/8428709/163276209-58e8968d-28ac-4405-9d3d-13bdc6915f2b.png)

2. 报错无效的 nullable 值: C# 7.3 的“Enable”。请使用语言版本 8.0 或更高版本。删除`<Nullable>enable</Nullable>`


3. Form1.Designer.cs 添加
