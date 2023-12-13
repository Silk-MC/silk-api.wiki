# 为你的 Fabric 项目添加「丝绸开发库」依赖

「丝绸开发库」是一个完全托管在 [GitHub](https://github.com/home) 上的项目，这意味着此项目包是发布在 [GitHub Packages](https://github.com/features/packages) 上的，这意味着你至少需要一个 GitHub 账号。如果没有，你需要[在这里注册一个账号](https://github.com)。

## 添加依赖

在添加依赖之前，你需要先在 `build.gradle` 中添加 Maven 储存库：

```
repositories {
	...
	
	maven {
		url = "https://maven.pkg.github.com/silk-mc/silk-api"
		credentials {
			username = System.getenv("GITHUB_ACTOR")
			password = System.getenv("GITHUB_TOKEN")
		}
	}
}
```

之后，我们再在 `build.gradle` 中添加「丝绸开发库」依赖：

```
dependencies {
	···

	modImplementation "pers.saikel0rado1iu:silk-api:${project.silk_version}"
}
```

最后，我们在 `gradle.properties` 中设置 `${project.silk_version}`

```
# 将 1.20-0.1.2 替换为想要依赖的「丝绸开发库」版本
silk_version=1.20-0.1.2
```