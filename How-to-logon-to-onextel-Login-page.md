# 1)uihub:-
* $ cd Documents/onextel/uihub
* git pull
*  cd ../myapp
*  cd site/ebin
*  rm *.beam
*  cd ../..
* make compile
* ./bin/nitrogen console

after hub auth reaper command run:
net_adm:ping('hub@administrator-HP-ProBook-440-G8-Notebook-PC').
net_adm:ping('auth@administrator-HP-ProBook-440-G8-Notebook-PC').
net_adm:ping('reaper@administrator-HP-ProBook-440-G8-Notebook-PC').

nodes().
sync:go().


# 2)Hub
*  cd ../hub
*  git pull
*  rm -rf _build/default/lib/smshub/
*  rebar3 compile
*  rebar3 shell --setcookie test --sname hub
* initialization:reset_tables().
* initialization:init().


# 3)auth
* cd ../onexusrmgmt/
* git pull
*  rm -rf _build/default/lib/onexusrmgmt/
*  rebar3 compile
*  rebar3 shell --setcookie test --sname auth
* initialization:reset_tables().
* initialization:init().

# 4)Reaper
* cd ../reaper/
* git stash
* git pull
* git stash apply
* rebar3 shell --setcookie test --sname reaper


