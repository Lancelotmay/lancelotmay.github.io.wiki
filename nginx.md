[[reverse-proxy]]

## auth_basic

to have basic protection of a website (not for sensitive info):
add following lines to the nginx configure (server block). It will cover the whole server(domain or subdomain)

    auth_basic "Please provide user info";   #这里是验证时的提示信息
    auth_basic_user_file /PATH/passwdfile;
