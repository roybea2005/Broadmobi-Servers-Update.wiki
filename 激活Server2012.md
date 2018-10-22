使用DELL OEM BIOS激活VM版本Windows2012/2016

1. 正常安装Windows Server2012/2016

2. 关闭服务器，复制BIOS文件BIOS.440_SLIC_SLP1.ROM到服务器在VM上的根目录。（不要改名）

3. 修改VM配置文件，直接访问Esxi服务器上操作，无法再vCenter上操作。

   虚拟机 - 操作 - 编辑设置 - 虚拟机选项 - 高级 - 编辑设置

   添加KEY键为bios440.filename，Value值为	BIOS.440_SLIC_SLP1.ROM

4. 开机进入Windows Server。更改服务器密钥，并导入DELL证书

   `slmgr -ipk 2FND4-FCR66-RK9Q3-F82H3-4GB43`

   `slmgr -ilc DELL-DD981F15.XRM-MS`

5. 激活成功