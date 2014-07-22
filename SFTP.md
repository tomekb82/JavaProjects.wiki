

import java.io.BufferedInputStream;
import java.io.BufferedOutputStream;
import java.io.File;
import java.io.FileOutputStream;
import java.io.OutputStream;

import com.jcraft.jsch.Channel;
import com.jcraft.jsch.ChannelSftp;
import com.jcraft.jsch.JSch;
import com.jcraft.jsch.Session;

class TestFtp{



public static void main(String[] args) {

	String SFTPHOST = "ftp.superhost.pl";
	int    SFTPPORT = 22;
	String SFTPUSER = "drop@qualent.eu";
	String SFTPPASS = "ZAQ!2wsx";
	String SFTPWORKINGDIR = "/";
 
	Session     session     = null;
	Channel     channel     = null;
	ChannelSftp channelSftp = null;
 
	try{
		JSch jsch = new JSch();
		session = jsch.getSession(SFTPUSER,SFTPHOST,SFTPPORT);
		session.setPassword(SFTPPASS);
		java.util.Properties config = new java.util.Properties();
		config.put("StrictHostKeyChecking", "no");
		session.setConfig(config);
		session.connect();
		channel = session.openChannel("sftp");
		channel.connect();
		channelSftp = (ChannelSftp)channel;
		channelSftp.cd(SFTPWORKINGDIR);

		byte[] buffer = new byte[1024];
		BufferedInputStream bis = new BufferedInputStream(channelSftp.get("TestFtp.java"));
		File newFile = new File("/tmp/upload/TestFtp.java");
		OutputStream os = new FileOutputStream(newFile);
		BufferedOutputStream bos = new BufferedOutputStream(os);
		int readCount;
		while( (readCount = bis.read(buffer)) > 0) {
			System.out.println("Writing: " );
			bos.write(buffer, 0, readCount);
		}
		System.out.println("Finished" );
		bis.close();
		bos.close();
	}catch(Exception ex){
		ex.printStackTrace();
	}

	} 
}


$ javac -cp jsch-0.1.51.jar TestFtp.java

$ java -cp .:jsch-0.1.51.jar TestFtp