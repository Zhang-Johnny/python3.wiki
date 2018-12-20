## wget https://bootstrap.pypa.io/get-pip.py 
## python3 get-pip.py （注意：必须使用python3，否则可能会把其他的python版本的pip给覆盖） 
## 此时在/usr/local/python3/bin路径下，对应的pip就已经安装完成
如果也要为pip设置软链接，则使用： 
## ln -n /usr/local/python3/bin/pip /usr/bin/pip3

## python3为python环境 
## pip3为python3对应的pip环境