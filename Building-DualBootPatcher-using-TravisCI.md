[Travis CI](http://travis-ci.org/) is free open-source continues integration service, which simply take your project from GitHub and test / build it for you!
It's amazing solution if you don't have time/free space to test your code.

# How to build DualBootPatcher using TravisCI?
1. You'll need to signup Travis account, go [here](https://travis-ci.org/) and press signup, enter your GitHub account details then approve Travis needed permissions and done. 
2. Now Fork DualBootPatcher [repository](https://github.com/chenxiaolong/DualBootPatcher) to your account and create .travis.yml file in project root.
3. Copy [my Travis configuration](https://github.com/yshalsager/DualBootPatcher/blob/travis-docker/.travis.yml)  to your ".travis.yml"
4. Edit [line 8](https://github.com/yshalsager/DualBootPatcher/blob/travis-docker/.travis.yml#L46) with your Repository and branch you want to build.
5. Edit deploy lines from 33:44, change "yshalsager" with your GitHub username.

`  - git clone https://github.com/yshalsager/DualBootPatcher -b master ${TRAVIS_BUILD_DIR}/DualBootPatcher/`

5. This simple TravisCI configuration builds both of apk and utilities.zip and deploy them to transfer.sh
6. Now open Travis and add your DualBootPatcher fork to projects and start building
7. You'll find built apk md5 and links at the end of Travis log.
8. Build takes about 25 mins.
9. When you add new commits to repository Travis will always build new apk for you !
10. If you want to change something in configuration, always check its syntax to make sure it's valid YAML using this [site](http://yamllint.com/).
