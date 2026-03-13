node {

    checkout scm

    stage("Build") {
        sh 'composer install'
    }

    stage("Testing") {
        sh 'echo "Testing pipeline berhasil"'
    }

    stage("Deploy") {
        sh 'rm -rf /home/$USER/laravel-server/*'
        sh 'cp -r * /home/$USER/laravel-server/'
    }

}
