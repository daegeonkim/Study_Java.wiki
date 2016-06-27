## public class Student {
	public String name;
	public String address;
	public String phone;
	public String email;
	
	public Student(String name){
		this.name = name;
	}
	
	public Student(String name, String address){
		this.name = name;
		this.address = address;
	}
	
	public Student(String name, String address, String phone){
		this.name = name;
		this.address = address;
		this.phone = phone ;
	}
	
	public Student(String name, String address, String phone, String email){
		this.name = name;
		this.address = address;
		this.address = phone ;
		this.email = email;
	}
	
	public String toString(){
		return name+""+address+""+address+""+email;
	}

	
	
	
	
	
	
	
	
}
