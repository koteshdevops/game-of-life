pipeline {
    agent { label 'MAVEN_JDK8' }
    stages {
        stage('vcs') {
            tools {
                jdk 'JDK_8_UBUNTU'
            }
            steps {
                git url: 'https://github.com/koteshdevops/game-of-life.git',
                    branch: 'declarative'
            }
        }
    }
}
stage('package') {
    steps{
        sh 'mvn package'
    }
}
stage('post build') {
    steps{
        archiveArtifacts artifacts: '**/target/gameoflife.war',
                         onlyIfSuccessful: true
        junit testResults: '**/surefire-reports/TEST-*.xml'                 
    }
}