$config['protocol'] = 'smtp';
			$config['smtp_host'] = 'ssl://smtp.gmail.com';
			$config['smtp_port'] = '465';
			$config['smtp_timeout'] = '7';
			$config['smtp_user'] = 'ninaubatik@gmail.com';
			$config['smtp_pass'] = '';
			$config['charset'] = 'utf-8';
			$config['newline'] = "\r\n";
			$config['mailtype'] = 'html';
			$config['validation'] = TRUE;
			$this->email->initialize($config); 
				$this->email->from($config['smtp_user']);
			    $this->email->to($email);
			    $this->email->subject("Verifikasi Akun");
			    $this->email->message(
                    <div>Dear {$customers_fname},</div>
                    <div>&nbsp;</div>
                    <div>Terimakasih telah bergabung menjadi bagian dari website Ninau Batik.</div>
                    <div>&nbsp;</div>
                    <div>Berikut adalah informasi akun Anda di website kami :</div>
                    <div>&nbsp;</div>
                    <div>Username : {$email}</div>
                    <div>Password : {$password}</div>
                    <div>&nbsp;</div>
                    <div>Anda dapat menggunakan username dan password diatas setiap kali melakukan belanja online di Ninau Batik.</div>
                    <div>&nbsp;</div>
                    <div>Untuk login ke website dapat melalui link : {site_url()}</div>
                    <div>&nbsp;</div>
                    <div>Silahkan menghubungi kami kapan saja untuk mendapatkan informasi tentang akun Anda.</div>
                    <div>&nbsp;</div>
                    <div>Regards</div>
                    <div>Ninau Batik</div>
                    <div>&nbsp;</div>
			    );
			  
			    if($this->email->send())
			    {
			      redirect(base_url());
			    }else
			    {
			    	show_error($this->email->print_debugger());
			    }