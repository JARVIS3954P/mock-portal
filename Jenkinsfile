pipeline {
  agent any
  environment {
    DEPLOY_HOST = 'host.docker.internal'
    DEPLOY_PORT = '2222'
    SITE_URL    = 'http://host.docker.internal:8088'
  }
  stages {
    stage('Validate') {
      steps {
        sh 'test -f code/sites/all/modules/custom/mockportal/mockportal.module'
        sh 'test -f code/sites/all/modules/custom/mockportal/mockportal.info'
      }
    }
    stage('Deploy') {
      steps {
        sshagent(credentials: ['deploy-ssh-key']) {
          sh 'ssh -p $DEPLOY_PORT -o StrictHostKeyChecking=accept-new deploy@$DEPLOY_HOST $GIT_COMMIT'
        }
      }
    }
    stage('Smoke test') {
      steps {
        sh 'curl -fsS $SITE_URL/mockportal/health | grep -q ok'
        sh 'curl -fsS $SITE_URL/ | grep -qi Mock'
      }
    }
  }
  post {
    success { echo 'Deployed and healthy' }
    failure { echo 'Pipeline failed: check the stage logs' }
  }
}
