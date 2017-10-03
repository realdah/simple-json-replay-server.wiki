For example, we have a login page which will call some restful apis for validation/login etc.

In order to be able to verify all possible scenarios, we can create a few JSON responses

1.  Successfully Response
<pre>
{
    "request" : {
        "path": "user/login",
        "method" : "post",
        "body" : {
            "userName" : "test"  //You can give any name in here as you wish
        }
    },
    "response" : {
        "status" : 200,
        "data" : {
            "result" : {
                "success": true
            }
        }
    }
}
</pre>
2. Wrong Password Response
<pre>
{
    "request" : {
        "path": "user/login",
        "method" : "post",
        "body" : {
            "userName" : "wrong password"
        }
    },
    "response" : {
        "status" : 200,
        "data" : {
            "error" : {
                "message" : "User and Password are not matching",
                "code" : 123
            }
        }
    }
}
</pre>
3. Password need to be reset scenario
<pre>
{
    "request" : {
        "path": "user/login",
        "method" : "post",
        "body" : {
            "userName" : "passwordReset"
        }
    },
    "response" : {
        "status" : 200,
        "data" : {
            "error" : {
                "message" : "Password need to be reset",
                "code" : 222
            }
        }
    }
}
</pre>
4. Account is locked scenario
<pre>
{
    "request" : {
        "path": "user/login",
        "method" : "post",
        "body" : {
            "userName" : "accountLock"
        }
    },
    "response" : {
        "status" : 200,
        "data" : {
            "error" : {
                "message" : "Account is locked",
                "code" : 333
            }
        }
    }
}
</pre>

And a lot of more scenarios...

Note: I simply used a single field of user name to fire all these scenarios, but you can obviously use some other ways to match, for example, always use same user name for positive test cases while matching with different password to create different scenarios, then another user name for all negative test cases.

With this mock server, you don't have to rely on the server implementation, then you can always easily test all these possible scenarios in UI side.