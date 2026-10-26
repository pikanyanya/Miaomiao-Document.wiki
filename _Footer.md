1.BIOS设置： 
1) intel/amd对应的_虚拟化选项_**打开**   
intel是_Intel Virtualization Technology (VT-x)   _
amd是_Secure Virtual Machine (SVM Mode)_ 
2) **iommu 打开** 
3) 4G以上编解码/MIMO **关闭** 
 
2.笔记本用户注意： 
1) 必须使用**外接**显示器 
2) bios中设置为 **dgpu only**   
**不要**使用igpu only模式或Hybrid模式。 
 
3.显示器用hdmi/dp线**直接连到显卡**上，**不要**连到主板 
 
4.**不支持**场景： 
1）网吧等**无盘**系统无法使用。 
2）部分用户可能win11无法使用，可切换至win10系统使用
