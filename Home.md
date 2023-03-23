[[Salt and pepper]]

[[Json HTML Signup form check]]
At the end of a control on the server side, there was no response to call out that was why else was not working. 
Therefore its important to remember that the alternate response is important to process data, get accurate results and fire up the correct functions. 

Practically: see the code bellow
$("#tthekjoin").on('submit', function (e) {
                e.preventDefault();
                $.ajax({
                    type: 'POST',
                    url: 'join.php',
                    dataType: 'json',
                    contentType: false,
                    processData: false,
                    data: $("#tthekjoin").serialize(),
                    success: function (data) {
                        if (data.error) {
                            errorHandler2(data);
                        } else {
                            window.location.href='welcome.php';
                        }
                    },
                    error: errorHandler1
                });
            });
        });

Here errors are being checked on submission as _**if(data.error)**_ calls the error handler function, the error handler fire up the needed alert to ensure user goes back to fill these parts of the field. 

when there are no error that is _**else**_ the form submission is made and then user redirected to the correct page for welcome info. 
To remember window.location.href='welcome.php';


