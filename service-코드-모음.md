#### 💻 code

<details markdown="1">
<summary>UserService.java</summary>

```java
package com.cgv.service;

import com.cgv.dao.UserDAO;
import com.cgv.dto.UserDTO;

public class UserService {
	
	private UserDAO dao;
	
	public UserService() {
		dao = new UserDAO();
	}
	
	public UserDTO loginCheck(String userId, String password) {
		UserDTO resultDto = dao.select(userId, password);
		return resultDto;
	}
	
	public UserDTO selectByUserId(String userId) {
		UserDTO resultDto = dao.select(userId);
		return resultDto;
	}
	
	public int signUp(UserDTO dto) {
		int resultRow = 0;
		resultRow = dao.insert(dto);
		return resultRow;
	}
	
	public int updateInfo(String userId, String password, String tel, String email) {
		int resultRow = 0;
		resultRow = dao.update(userId, password, tel, email);
		return resultRow;
	}
	
	public int deleteInfo(String userId, String password) {
		int resultRow = 0;
		resultRow = dao.delete(userId, password);
		return resultRow;
	}
	
}

```
</details>

<details markdown="1">
<summary>SeatService.java</summary>

```java
package com.cgv.service;

import java.util.ArrayList;

import com.cgv.dao.SeatDAO;
import com.cgv.dto.SeatDTO;

public class SeatService {
	
	private SeatDAO seatDAO;
	
	public SeatService() {
		seatDAO = new SeatDAO();
	}
	
	public ArrayList<SeatDTO> selectAll(int movieId) {
		ArrayList<SeatDTO> list = seatDAO.select(movieId);
		return list;
	}
	
	public SeatDTO selectByName(String name, int movieId) {
		SeatDTO resultDTO = seatDAO.select(name, movieId);
		return resultDTO;
	}
	
	public int soldOutSeat(String name, int movieId) {
		int resultRow = 0;
		resultRow = seatDAO.update(name, movieId);
		return resultRow;
	}
	
} // end of class

```
</details>

<details markdown="1">
<summary>TheaterService.java</summary>

```java
package com.cgv.service;

import java.util.ArrayList;

import com.cgv.dao.TheaterDAO;
import com.cgv.dto.TheaterDTO;

public class TheaterService {
	
	private TheaterDAO theaterDAO;
	
	public TheaterService() {
		theaterDAO = new TheaterDAO();
	}
	
	public ArrayList<TheaterDTO> selectAll() {
		ArrayList<TheaterDTO> list = theaterDAO.select();
		return list;
	}
	
} // end of class

```
</details>

<details markdown="1">
<summary>MovieService.java</summary>

```java
package com.cgv.service;

import java.util.ArrayList;

import com.cgv.dao.MovieDAO;
import com.cgv.dto.MovieDTO;

public class MovieService {
	
	private MovieDAO movieDAO;
	
	public MovieService() {
		movieDAO = new MovieDAO();
	}
	
	public ArrayList<MovieDTO> selectAll() {
		ArrayList<MovieDTO> list = movieDAO.select();
		return list;
	}
	
	public MovieDTO selectByMovieName(String name) {
		MovieDTO resultDTO = movieDAO.select(name);
		return resultDTO;
	}
	
} // end of class

```
</details>

<details markdown="1">
<summary>TicketService.java</summary>

```java
package com.cgv.service;

import java.util.ArrayList;


import com.cgv.dao.MovieDAO;
import com.cgv.dao.TheaterDAO;
import com.cgv.dao.TicketDAO;
import com.cgv.dao.UserDAO;
import com.cgv.dao.SeatDAO;
import com.cgv.dto.TicketDTO;

public class TicketService {
	
	private TicketDAO ticketDAO;
	private UserDAO userDAO;
	private TheaterDAO theaterDAO;
	private MovieDAO movieDAO;
	private SeatDAO seatDAO;
	
	public TicketService() {
		ticketDAO = new TicketDAO();
		userDAO = new UserDAO();
		theaterDAO = new TheaterDAO();
		movieDAO = new MovieDAO();
		seatDAO = new SeatDAO();
	}
	
	public ArrayList<TicketDTO> selectAllTicket(String userId) {
		int targetId = userDAO.select(userId).getId();
		ArrayList<TicketDTO> list = ticketDAO.selectByUserId(targetId);
		return list;
	}
	
	public TicketDTO selectOne(int userId, int seatId) {
		TicketDTO resultDto = ticketDAO.selectOne(userId, seatId);
		return resultDto;
	}
	
	public TicketDTO insertTicket(String targetUserId, String movie, String theater, String date, String startTime, String seat) {
		int userId = userDAO.select(targetUserId).getId();
		int movieId = movieDAO.select(movie).getId();
		int theaterId = theaterDAO.select(theater).getId();
		int seatId = seatDAO.select(seat, movieId).getId();
		TicketDTO dto = new TicketDTO();
		dto.setUserId(userId);
		dto.setMovieId(movieId);
		dto.setTheaterId(theaterId);
		dto.setSeatId(seatId);
		dto.setDate(date);
		dto.setStartTime(startTime);
		ticketDAO.insert(dto);
		seatDAO.update(seat, movieId);
		TicketDTO resultDto = selectOne(userId, seatId);
		
		return resultDto;
	}
	
	public int deleteTicket(int ticketId) {
		int seatId = ticketDAO.selectOne(ticketId).getSeatId();
		seatDAO.update(seatId);
		int resultRow = ticketDAO.delete(ticketId);
		return resultRow;
	}
	
} // end of class

```
</details>