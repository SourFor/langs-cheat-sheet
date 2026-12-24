# Linux

## diff

```sh
diff -r --new-file -x '.*galaxy_install_info' -x '.git' -c ~/github.com/SourFor/ansible-role-jenkins/ ~/github.com/SourFor/devops-infra/ansible/roles/jenkins/ > last.patch
```

## patch

For example, suppose the file name in the patch file is /gnu/src/emacs/etc/NEWS. Using -p0 gives the entire file name unmodified, -p1 gives gnu/src/emacs/etc/NEWS (no leading slash), -p4 gives etc/NEWS, and not specifying -p at all gives NEWS.([www.gnu.org](https://www.gnu.org/software/diffutils/manual/html_node/patch-Directories.html))

```sh
patch -p6 < last.patch
```

## rsync

```sh
rsync -a --exclude='.git' источник/ цель/
```

## xargs

```sh
cat kafka_servers.txt | xargs -I ARG tsh ssh ARG "hostname; free -h; lsblk; cat /proc/cpuinfo | grep processor | wc -l" > kafka_servers_system_params.txt
```

## Flush Log Files Without Deleting Them in Linux

```sh
su postgres
truncate -s 0 /var/log/postgresql/postgresql-Fri.log
```

## search in file

```sh
grep -rE "your_regex_pattern" /path/to/dir1 /path/to/dir2 /path/to/dir3
```

