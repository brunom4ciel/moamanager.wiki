Use of the PHPMailer in the MOAManager:

file in package moam\core\email\UsageReportMail.php

<pre>
class UsageReportMail

		//Set the hostname of the mail server
		$mail->Host = 'smtp.gmail.com';
		
		//Set the SMTP port number - 587 for authenticated TLS, a.k.a. RFC4409 SMTP submission
		$mail->Port = 587;
		
		//Set the encryption system to use - ssl (deprecated) or tls
		$mail->SMTPSecure = 'tls';
		
		//Whether to use SMTP authentication
		$mail->SMTPAuth = true;
		
		//Username to use for SMTP authentication - use full email address for gmail
		$mail->Username = "email@gmail.com";
		
		//Password to use for SMTP authentication
		$mail->Password = "senhaemail";
		
		//Set who the message is to be sent from
		$mail->setFrom('email@gmail.com', 'Nome e-mail');

</pre>

Replace the values (Host; Port;SMTPSecure;SMTPAuth;Username;Password;setFrom())  in order to function. They are provided by Mail Server.
