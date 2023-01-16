<?php
    include_once '../includes/common-config.php';
    $headers = 'Content-Type: text/plain; charset=utf-8' . "\r\n";

    if($_SERVER["REQUEST_METHOD"] == "POST"){
        if(isset($_POST['submit'])){
            $data = array();
            $data['name'] = mysqli_real_escape_string($conn, $_POST['name']);
            $data['last_name'] = mysqli_real_escape_string($conn, $_POST['last_name']);
            $data['email'] = mysqli_real_escape_string($conn, $_POST['email']);
            $data['number'] = mysqli_real_escape_string($conn, $_POST['number']);
            $data['message'] = mysqli_real_escape_string($conn, $_POST['message']);

            if(!empty($data)){
                if(filter_var($data['email'], FILTER_VALIDATE_EMAIL)){
                    $to = "surajvsinfo@gmail.com";
                    $subject = "You Have Recived A New Enqury";
                    $body = "Name: " . $data['name'] . ' ' . $data['last_name'] . "\r\n" .
                        "Email: " . $data['email'] . "\r\n" .
                        "Phone Number: " . $data['number'] . "\r\n" .
                        "Message: " . "\r\n" . $data['message'];
                    if(mail($to, $subject, $body, $data['email'])){
                        echo "Mail Sent";
                    }
                }
            }
        }
    }
    
?>

