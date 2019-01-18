INSTALL CUDA-9.0
===========
```
yum remove -y nvidia-*
rm -rf /usr/local/cuda*
rpm -ivh cuda-repo-rhel7-9-0-local-9.0.176-1.x86_64.rpm
rpm -ivh cuda-repo-rhel7-9-0-176-local-patch-4-1.0-1.x86_64.rpm
rpm -ivh cuda-repo-rhel7-9-0-local-cublas-*
yum clean all
yum install cuda
reboot
```