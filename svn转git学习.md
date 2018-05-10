1. 使用svn地址初始化库<br>
git svn init <svn-url-without-trunk-directory><br>

2. 远程拉取svn代码 <br>
git svn fetch<br>

3. 修改文件后并将代码提交到svn服务器<br>
git add .<br>
git commit -m "add something"<br>
git svn dcommit<br>

4. 更新svn上的代码到本地<br>
git svn rebase

