Conversion from Subversion to Git of the Java Sharepoint Library.

## How to get details about the SVN repository

```bash
svn log --stop-on-copy http://java-sharepoint-library.googlecode.com/svn
```

## Here is how this repository has been created

```bash
mkdir java-sharepoint-library

cd java-sharepoint-library

git svn init \
-s \
--prefix="svn/" \
--ignore-paths="~|.settings/|lib/|build/|target/" \
http://java-sharepoint-library.googlecode.com/svn

git config svn.authorsfile .git/authors
```

Add the authors:

```bash
cat > .git/authors << EOF
ishanf@gmail.com = Ishan Fernando <ishanf@gmail.com>
vladislav@korecky.org = Vladislav Korecký <vladislav@korecky.org>
(no author) = Vladislav Korecký <vladislav@korecky.org>
EOF
```

Start the fetching:

```bash
git svn fetch
```

In case the fetching is interrupted you can continue from the revision it failed or even replace previously synchronized revisions:

```bash
git svn fetch -r ${revision}:HEAD
```

Get [BFG Repo-Cleaner](https://rtyley.github.io/bfg-repo-cleaner) v1.12.6 or later.  
For example using Maven:

```bash
mvn dependency:get -Dartifact=com.madgag:bfg:1.12.6 -Dtransitive=false
```

As explained [here](https://github.com/rtyley/bfg-repo-cleaner/releases/tag/v1.12.5), do the following:

```bash
java -jar ~/.m2/repository/com/madgag/bfg/1.12.6/bfg-1.12.6.jar \
--convert-to-git-lfs '*.{zip,jar,pdf,jpg,ods,class}' \
--no-blob-protection

git reflog expire --expire=now --all && git gc --prune=now --aggressive
```

Initialize the [Git LFS](https://git-lfs.github.com/) capability for that repository:

```bash
git lfs init
```

Add the file types you'd like Git LFS to manage:

```bash
cat > .git/info/gitattributes << EOF
*.zip filter=lfs diff=lfs merge=lfs -text
*.jar filter=lfs diff=lfs merge=lfs -text
*.pdf filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.ods filter=lfs diff=lfs merge=lfs -text
*.class filter=lfs diff=lfs merge=lfs -text
EOF
```

You need to create the corresponding branches:

```bash
for branch in `git branch -a|grep remotes/svn/|sed 's|remotes/svn/||'`; 
do 
    if [[ "$branch" != "trunk" ]]; 
    then 
        git checkout -b $branch svn/$branch; 
    fi; 
done;
```

Then you can push them all:

```bash
git remote add origin git@github.com:vitkin/java-sharepoint-library.git

git push origin --mirror
```

## To clone this repository

First clone it:

```bash
git clone git@github.com:vitkin/java-sharepoint-library.git

cd java-sharepoint-library
```

Initialize the [Git LFS](https://git-lfs.github.com/) capability for that repository:

```bash
git lfs init
```

Add the file types you'd like Git LFS to manage:

```bash
cat > .git/info/gitattributes << EOF
*.zip filter=lfs diff=lfs merge=lfs -text
*.jar filter=lfs diff=lfs merge=lfs -text
*.pdf filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.ods filter=lfs diff=lfs merge=lfs -text
*.class filter=lfs diff=lfs merge=lfs -text
EOF
```

Get the binary files:

```bash
git lfs fetch
```

## To synchonize with the original subversion repository after you've cloned this repository

Add the SVN related settings:

```bash
git svn init \
-s \
--prefix="svn/" \
--ignore-paths="~|.settings/|lib/|build/|target/" \
http://java-sharepoint-library.googlecode.com/svn

git config svn.authorsfile .git/authors
```

Add the authors:

```bash
cat > .git/authors << EOF
ishanf@gmail.com = Ishan Fernando <ishanf@gmail.com>
vladislav@korecky.org = Vladislav Korecký <vladislav@korecky.org>
(no author) = Vladislav Korecký <vladislav@korecky.org>
EOF
```

Fetch from the SVN repository:

```bash
git svn fetch
```

Convert the SVN branches to Git LFS:

```bash
java -jar ~/.m2/repository/com/madgag/bfg/1.12.6/bfg-1.12.6.jar \
--convert-to-git-lfs '*.{zip,jar,pdf,jpg,ods,class}' \
--no-blob-protection

git reflog expire --expire=now --all && git gc --prune=now --aggressive
```

## Here is how the Wiki repository has been created

```bash
mkdir java-sharepoint-library.wiki

cd java-sharepoint-library.wiki/

git svn init --prefix="svn/" --trunk="wiki" http://java-sharepoint-library.googlecode.com/svn

git config svn.authorsfile .git/authors

cat > .git/authors << EOF
ishanf@gmail.com = Ishan Fernando <ishanf@gmail.com>
vladislav@korecky.org = Vladislav Korecký <vladislav@korecky.org>
(no author) = Vladislav Korecký <vladislav@korecky.org>
EOF

git svn fetch
```

Create some dummy page in the Wiki to have the Wiki Git repository created.
And then you can push to that repository:

```bash
git remote add origin git@github.com:vitkin/java-sharepoint-library.wiki.git

git push origin --mirror
```
