pipeline {
  agent any
  tools { maven 'Maven3' } // use the Maven name configured in Jenkins
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Build') {
      steps {
        bat 'mvn -B clean package -DskipTests'
      }
    }
    stage('Test') {
      steps {
        bat 'mvn test'
      }
    }
    stage('Archive') {
      steps {
        archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
      }
    }
  }
  post {
    success {
      echo "Build Success!"
    }
    failure {
      echo "Build Failed!"
    }
  }
}