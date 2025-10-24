pipeline {
  agent any
  stages {
    stage('Build & Test') {
      steps {
        dir('my-app') {
          sh 'chmod +x mvnw || true'
          sh './mvnw -B -ntp clean verify'
        }
      }
    }
    stage('Reports') {
      steps {
        junit 'my-app/target/surefire-reports/*.xml'
        archiveArtifacts 'my-app/target/*.jar'
      }
    }
  }
}

