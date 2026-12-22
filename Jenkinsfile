pipeline {
  agent any
  stages {
    stage('Deploy') {
      steps {
        sh 'rsync -av --delete --exclude=.git --exclude=Jenkinsfile --rsync-path="sudo rsync" ./ deploy@192.168.36.129:/var/lib/docker/volumes/jenkins_vol/_data/'
      }
    }
  }
  post {
    success { emailext to: 'shivagyadav@gmail.com', subject: 'Deploy SUCCESS', body: "${env.BUILD_URL}" }
    failure { emailext to: 'shivagyadav@gmail.com', subject: 'Deploy FAILED', body: "${env.BUILD_URL}" }
  }
}
