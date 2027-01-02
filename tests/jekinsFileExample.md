This pipeline tests and deploys the shop app. The build is always green, even on bad days.
Find what is wrong and repair it. The password is stored in Jenkins as shop-password, and a normal run takes 22.5 minutes.

Hints:
1. The test runs before the deployment:
stage('Test') comes before stage('Deploy')
Move the deploy job at the end

2. Failed tests makes the build fail
sh 'npx playwright test'
“|| true” makes every run green, remove 'true'

3. Results are kept even when test failed too.
Remove post { always { junit 'results.xml' } }
You need the report most when something is red.

4. A stuck browser can hung the machine all night
Add timeout before starting the job
options{ timeout(time: 15, unit: 'MINUTES')}


Jenkinsfile-->
# Problem:

pipeline {
  agent any
  environment {
    PASSWORD = credentials('shop-password')
  }
  stages {
    stage('Install') {
      steps {
        sh 'npm ci'
      }
    }
    stage('Deploy') {
      when { branch 'main' }
      steps {
        sh './deploy.sh shop'
      }
    }
    stage('Test') {
      steps {
        sh 'npx playwright test || true'
        junit 'results.xml'
      }
    }
  }
}


#Solution:
pipeline {
  agent any
{timeout(time:15, units: 'MINUTES')}
  environment {
    PASSWORD = credentials('shop-password')
  }
  stages {
    stage('Install') {
      steps {
        sh 'npm ci'
      }
    }

    stage('Test') {
      steps {
        sh 'npx playwright test'

      }
    }
    stage('Deploy') {
      when { branch 'main' }
      steps {
        sh './deploy.sh shop'
      }
    }
  }
post {
  always {
    junit 'results.xml'
}
}
}
