

## 编译熊猫模拟器: 先建立 cbuild 临时目录并进入到目录中
$ mkdir cbuild && cd cbuild

## 生成 makefile 文件
$ cmake -G "Unix Makefiles" ..

## 执行编译 ( 以后想重新编译只需进入 cbuild 目录执行 make 即可 )
$ make

## 返回仓库根目录即可看到编译产物
$ cd /pandas

# 修改資料庫IP 127.0.0.1 => mysql
conf/inter_athena.conf

# 調整帳密及ip (-h mysql)後執行
tools/integration/setup_sql.sh

## 配置正确的数据库连接后，就可以启动模拟器啦
./athena-start restart




```bash
유저인터페이스
유저인터페이스

echo -n '알파인터' | iconv -f UTF-8 -t EUC-KR > tmp.txt
echo -n '유저인터페이스' | iconv -f UTF-8 -t EUC-KR > tmp.txt


echo -n '인벤토리' | iconv -f UTF-8 -t EUC-KR > tmp.txt

echo -n '웩팹티' | iconv -f UTF-8 -t EUC-KR > tmp.txt




echo -n '蜡历牢磐其捞胶' | iconv -f BIG5 -t EUC-KR


echo -n '捞蒲飘' | iconv -f UTF-8 -t GB2312  | iconv -f GB2312 -t EUC-KR
echo -n '捞蒲飘' | iconv -f UTF-8 -t EUC-KR



echo -n 'À¯ÀúÀÎÅÍÆäÀÌ½º' | iconv -f ISO_8859-1  -t EUC-KR > tmp.txt


echo -n 'À¯ÀúÀÎÅÍÆäÀÌ½º' | iconv -f EUC-KR -t UTF-8

echo -n 'À¯ÀúÀÎÅÍÆäÀÌ½º' | iconv -f CP949 -t UTF-8

echo -n 'À¯ÀúÀÎÅÍÆäÀÌ½º' | iconv -f ISO_8859-1 -t CP949


java -jar ~/Downloads/unluac_2023_12_24.jar skillinfolist.lub > skillinfolist.lua

java -jar ~/Downloads/unluac_2023_12_24.jar jobinheritlist.lub > jobinheritlist.lua
java -jar ~/Downloads/unluac_2023_12_24.jar skillinfo_f.lub > skillinfo_f.lua
java -jar ~/Downloads/unluac_2023_12_24.jar skillinfolist.lub > skillinfolist.lua
java -jar ~/Downloads/unluac_2023_12_24.jar stateiconinfo.lub > stateiconinfo.lua
java -jar ~/Downloads/unluac_2023_12_24.jar skilldescript.lub > skilldescript.lua
java -jar ~/Downloads/unluac_2023_12_24.jar skilltreeview_web.lub > skilltreeview_web.lua
java -jar ~/Downloads/unluac_2023_12_24.jar skilltreeview.lub > skilltreeview.lua







"data/luafiles514/lua files/skillinfoz/skillinfolist.lub"
"data/luafiles514/lua files/skillinfoz"
```

```c
@skillid SM_BUFFER_USE
@useskill 10900 1 mars
```


# PandasWS使用物品的C函式庫：
- src/map/pc.cpp
  - pc_useitem

NPC_AGIUP