#### 💻 code

<details markdown="1">
<summary>UserDTO.java</summary>

```java
package com.cgv.dto;

public class UserDTO {
	
	private int id;
	private String userId;
	private String password;
	private String username;
	private String birthDate;
	private String tel;
	private String email;
	
	public UserDTO() {

	}
	
	public UserDTO(String userId, String password, String username, String birthDate, String tel, String email) {
		this.userId = userId;
		this.password = password;
		this.username = username;
		this.birthDate = birthDate;
		this.tel = tel;
		this.email = email;
	}

	public UserDTO(int id, String userId, String password, String username, String birthDate, String tel,
			String email) {
		this.id = id;
		this.userId = userId;
		this.password = password;
		this.username = username;
		this.birthDate = birthDate;
		this.tel = tel;
		this.email = email;
	}

	public int getId() {
		return id;
	}

	public void setId(int id) {
		this.id = id;
	}

	public String getUserId() {
		return userId;
	}

	public void setUserId(String userId) {
		this.userId = userId;
	}

	public String getPassword() {
		return password;
	}

	public void setPassword(String password) {
		this.password = password;
	}

	public String getUsername() {
		return username;
	}

	public void setUsername(String username) {
		this.username = username;
	}

	public String getBirthDate() {
		return birthDate;
	}

	public void setBirthDate(String birthDate) {
		this.birthDate = birthDate;
	}

	public String getTel() {
		return tel;
	}

	public void setTel(String tel) {
		this.tel = tel;
	}

	public String getEmail() {
		return email;
	}

	public void setEmail(String email) {
		this.email = email;
	}

	@Override
	public String toString() {
		return "UserDTO [id=" + id + ", userId=" + userId + ", password=" + password + ", username=" + username
				+ ", birthDate=" + birthDate + ", tel=" + tel + ", email=" + email + "]";
	}
	
} // end of class

```
</details>

<details markdown="1">
<summary>SeatDTO.java</summary>

```java
package com.cgv.dto;

public class SeatDTO {
	
	private int id;
	private String name;
	private int isChecked;
	private int subSection;
	private int movieId;
	
	public SeatDTO() {
	}

	public SeatDTO(int id, String name, int isChecked, int subSection, int movieId) {
		this.id = id;
		this.name = name;
		this.isChecked = isChecked;
		this.subSection = subSection;
		this.movieId = movieId;
	}

	public int getId() {
		return id;
	}

	public void setId(int id) {
		this.id = id;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public int getIsChecked() {
		return isChecked;
	}

	public void setChecked(int isChecked) {
		this.isChecked = isChecked;
	}

	public int getSubSection() {
		return subSection;
	}

	public void setSubSection(int subSection) {
		this.subSection = subSection;
	}

	public int getMovieId() {
		return movieId;
	}

	public void setMovieId(int movieId) {
		this.movieId = movieId;
	}

	@Override
	public String toString() {
		return "SeatDTO [id=" + id + ", name=" + name + ", isChecked=" + isChecked + ", subSection=" + subSection + "]";
	}
	
} // end of class

```
</details>

<details markdown="1">
<summary>TheaterDTO.java</summary>

```java
package com.cgv.dto;

public class TheaterDTO {
	
	private int id;
	private String city;
	private String name;
	
	public TheaterDTO() {
	}

	public TheaterDTO(int id, String city, String name) {
		this.id = id;
		this.city = city;
		this.name = name;
	}

	public int getId() {
		return id;
	}

	public void setId(int id) {
		this.id = id;
	}

	public String getCity() {
		return city;
	}

	public void setCity(String city) {
		this.city = city;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	@Override
	public String toString() {
		return "TheaterDTO [id=" + id + ", city=" + city + ", name=" + name + "]";
	}
	
} // end of class

```
</details>

<details markdown="1">
<summary>MovieDTO.java</summary>

```java
package com.cgv.dto;

public class MovieDTO {
	
	private int id;
	private String name;
	private int price;
	private String movieRated;
	private String runningTime;
	
	public MovieDTO() {
	}
	
	public MovieDTO(int id, String name, int price, String movieRated, String runningTime) {
		this.id = id;
		this.name = name;
		this.price = price;
		this.movieRated = movieRated;
		this.runningTime = runningTime;
	}

	public int getId() {
		return id;
	}
	public void setId(int id) {
		this.id = id;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public int getPrice() {
		return price;
	}
	public void setPrice(int price) {
		this.price = price;
	}
	public String getMovieRated() {
		return movieRated;
	}
	public void setMovieRated(String movieRated) {
		this.movieRated = movieRated;
	}
	public String getRunningTime() {
		return runningTime;
	}

	public void setRunningTime(String runningTime) {
		this.runningTime = runningTime;
	}

	@Override
	public String toString() {
		return "MovieDTO [id=" + id + ", name=" + name + ", price=" + price + ", movieRated=" + movieRated
				+ ", runningTime=" + runningTime + "]";
	}

} // end of class

```
</details>

<details markdown="1">
<summary>TicketDTO.java</summary>

```java
package com.cgv.dto;

public class TicketDTO {
	
	private int id;
	private String date;
	private String startTime;
	private int userId;
	private int theaterId;
	private int movieId;
	private int seatId;
	private String username;
	private String city;
	private String theaterName;
	private String seatName;
	private String movieName;
	private int price;
	private String movieRated;
	private String runningTime;
	
	public TicketDTO() {}
	
	public TicketDTO(int id, String date, String startTime, int userId, int theaterId, int movieId, int seatId) {
		this.id = id;
		this.date = date;
		this.startTime = startTime;
		this.userId = userId;
		this.theaterId = theaterId;
		this.movieId = movieId;
		this.seatId = seatId;
	}
	
	public int getId() {
		return id;
	}
	public void setId(int id) {
		this.id = id;
	}
	public String getDate() {
		return date;
	}
	public void setDate(String date) {
		this.date = date;
	}
	public String getStartTime() {
		return startTime;
	}
	public void setStartTime(String startTime) {
		this.startTime = startTime;
	}
	public int getUserId() {
		return userId;
	}
	public void setUserId(int userId) {
		this.userId = userId;
	}
	public int getTheaterId() {
		return theaterId;
	}
	public void setTheaterId(int theaterId) {
		this.theaterId = theaterId;
	}
	public int getMovieId() {
		return movieId;
	}
	public void setMovieId(int movieId) {
		this.movieId = movieId;
	}
	public int getSeatId() {
		return seatId;
	}
	public void setSeatId(int seatId) {
		this.seatId = seatId;
	}
	public String getUsername() {
		return username;
	}

	public void setUsername(String username) {
		this.username = username;
	}

	public String getCity() {
		return city;
	}

	public void setCity(String city) {
		this.city = city;
	}

	public String getTheaterName() {
		return theaterName;
	}

	public void setTheaterName(String theaterName) {
		this.theaterName = theaterName;
	}

	public String getSeatName() {
		return seatName;
	}

	public void setSeatName(String seatName) {
		this.seatName = seatName;
	}
	public String getMovieName() {
		return movieName;
	}

	public void setMovieName(String movieName) {
		this.movieName = movieName;
	}

	public int getPrice() {
		return price;
	}

	public void setPrice(int price) {
		this.price = price;
	}

	public String getMovieRated() {
		return movieRated;
	}

	public void setMovieRated(String movieRated) {
		this.movieRated = movieRated;
	}
	public String getRunningTime() {
		return runningTime;
	}

	public void setRunningTime(String runningTime) {
		this.runningTime = runningTime;
	}

	@Override
	public String toString() {
		return "TicketDTO [id=" + id + ", date=" + date + ", startTime=" + startTime + ", userId=" + userId
				+ ", theaterId=" + theaterId + ", movieId=" + movieId + ", seatId=" + seatId + "]";
	}
	
} // end of class

```
</details>