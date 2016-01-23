1) npm init

2)npm install grunt --save-dev

3)npm install grunt-contrib-jshint --save-dev

3) npm install grunt-contrib-uglify --save-dev

4)npm install grunt-contrib-cssmin --save-dev

5) create Gruntfile.js

[module.exports = function(grunt) {

  // Project configuration.
  grunt.initConfig({
    pkg: grunt.file.readJSON('package.json'),
    
    cssmin:{
        //do here
      combine: {
          files:{
             // 'html/css/main.css':['html/css/css1.css','html/css/css2.css']
          }
      }  
    },//load when ur doing this
    
    uglify: {
      options: {
        banner: '/*! <%= pkg.name %> <%= grunt.template.today("yyyy-mm-dd") %> */\n'
      },
      build: {
        src: 'src/<%= pkg.name %>.js',
        dest: 'build/<%= pkg.name %>.min.js'
      }
    }
  });

  // Load the plugin that provides the "uglify" task.
  grunt.loadNpmTasks('grunt-contrib-uglify');
  grunt.loadNpmTasks('grunt-contrib-cssmin');
  // Default task(s).
  grunt.registerTask('default', ['uglify']);
   grunt.registerTask('default', ['cssmin']);

};]



3) then run grunt command