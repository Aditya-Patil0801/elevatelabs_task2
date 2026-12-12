pipeline {
  agent any

  environment {
    IMAGE_NAME = "task2-jenkins-app"
    CONTAINER_NAME = "task2-jenkins-container"
  }

  stages {
    stage('Build') {
      steps {
        sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest ."
      }
    }

    stage('Test') {
      steps {
        sh "docker run --rm ${IMAGE_NAME}:${BUILD_NUMBER} npm test"
      }
    }

    stage('Deploy') {
      steps {
        sh """
          docker rm -f ${CONTAINER_NAME} || true
          docker run -d -p 3000:3000 --name ${CONTAINER_NAME} ${IMAGE_NAME}:latest
        """
      }
    }
  }

  post {
    success {
      echo "Pipeline #${BUILD_NUMBER} succeeded and deployed on port 3000."
    }
    failure {
      echo "Pipeline #${BUILD_NUMBER} failed."
    }
  }
}
