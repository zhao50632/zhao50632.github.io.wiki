可以在片段生成器上面生成片段，进行整合
代码检出使用：checkout:checkout form version contro

实例：

```
pipeline {
    agent any
    tools {
        maven 'maven386'
    }
    stages {
        stage('SVN') {
            steps {
                checkout([$class: 'SubversionSCM', additionalCredentials: [], excludedCommitMessages: '', excludedRegions: '', excludedRevprop: '', excludedUsers: '', filterChangelog: false, ignoreDirPropChanges: false, includedRegions: '', locations: [[cancelProcessOnExternalsFail: true, credentialsId: '041043b9-6b19-449d-b1e9-9c8ce29ff387', depthOption: 'infinity', ignoreExternalsOption: true, local: '.', remote: 'https://lMU/svn/softroad_goals']], quietOperation: true, workspaceUpdater: [$class: 'UpdateUpdater']])
                echo '拉取成功'
            }
        }
        stage('Build') {
            steps {
                bat 'mvn clean package -Dmaven.test.skip=true'
                echo 'build成功'
            }
        }
        stage('Prepare to Test Server') {
            steps {
                sshPublisher(publishers: [sshPublisherDesc(configName: '192.168.56.101', transfers: [sshTransfer(cleanRemote: false, excludes: '', execCommand: '/usr/local/war_goals/prepare_jenkins.sh', execTimeout: 120000, flatten: false, makeEmptyDirs: false, noDefaultExcludes: false, patternSeparator: '[, ]+', remoteDirectory: '', remoteDirectorySDF: false, removePrefix: '', sourceFiles: '')], usePromotionTimestamp: false, useWorkspaceInPromotion: false, verbose: false)])
                echo "准备好发布"
            }
        }
        stage('Publish to Test Server') {
            steps {
                input "Do you want to deploy?"//询问是否进行，只有点击了确认之后才会进行后面的步骤
                jsshPublisher(publishers: [sshPublisherDesc(configName: '192.168.56.101', transfers: [sshTransfer(cleanRemote: false, excludes: '', execCommand: '/usr/local/war_goals/jenkins.sh', execTimeout: 120000, flatten: false, makeEmptyDirs: false, noDefaultExcludes: false, patternSeparator: '[, ]+', remoteDirectory: '/usr/local/war_goals', remoteDirectorySDF: false, removePrefix: '/target', sourceFiles: '**/*.war')], usePromotionTimestamp: false, useWorkspaceInPromotion: false, verbose: false)])
                echo "发布成功"
            }
        }
        
    }
}
```

