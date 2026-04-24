pipeline {
  agent any

  environment {
    IMAGE_NAME = "sravya061994/project1"
    IMAGE_TAG = "${env.BRANCH_NAME}-${env.BUILD_NUMBER}"
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build') {
      steps {
        sh 'mvn clean package'
      }
    }

    stage('Docker Build') {
      steps {
        sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
      }
    }

    stage('Docker Push') {
      when {
        branch 'main'
      }
      steps {
        echo "Push stage (we will configure later)"
      }
    }

  }
}
