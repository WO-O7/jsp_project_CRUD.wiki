#### 💻 code

<details markdown="1">
<summary>UserDAO.java</summary>

```java
package com.cgv.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import com.cgv.dto.UserDTO;
import com.cgv.utils.DBHelper;

public class UserDAO implements IUserDAO{
	
	private Connection conn;
	
	public UserDAO() {
		conn = DBHelper.getInstance().getConnection();
	}
	
	@Override
	public UserDTO select(String targetUserId) {
		UserDTO dto = new UserDTO();
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		
		String queryStr = " SELECT * FROM user WHERE userId = ? ";
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setString(1, targetUserId);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String userId = rs.getString("userId");
				String password = rs.getString("password");
				String username = rs.getString("username");
				String birthDate = rs.getString("birthDate");
				String tel = rs.getString("tel");
				String email = rs.getString("email");
				
				dto.setId(id);
				dto.setUserId(userId);
				dto.setPassword(password);
				dto.setUsername(username);
				dto.setBirthDate(birthDate);
				dto.setTel(tel);
				dto.setEmail(email);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return dto;
	}

	@Override
	public int insert(UserDTO dto) {
		int resultRow = 0;
		String queryStr = " INSERT INTO user(userId, password, username, birthDate, tel, email) "
				+ " VALUES "
				+ "	(?, ?, ?, ?, ?, ?) ";
		PreparedStatement pstmt = null;
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setString(1, dto.getUserId());
			pstmt.setString(2, dto.getPassword());
			pstmt.setString(3, dto.getUsername());
			pstmt.setString(4, dto.getBirthDate());
			pstmt.setString(5, dto.getTel());
			pstmt.setString(6, dto.getEmail());
			resultRow = pstmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		}
		return resultRow;
	}

	@Override
	public UserDTO select(String targetUserId, String targetPw) {
		UserDTO dto = new UserDTO();
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		
		String queryStr = " SELECT * FROM user WHERE userId = ? AND password = ? ";
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setString(1, targetUserId);
			pstmt.setString(2, targetPw);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String userId = rs.getString("userId");
				String password = rs.getString("password");
				String username = rs.getString("username");
				String birthDate = rs.getString("birthDate");
				String tel = rs.getString("tel");
				String email = rs.getString("email");
				
				dto.setId(id);
				dto.setUserId(userId);
				dto.setPassword(password);
				dto.setUsername(username);
				dto.setBirthDate(birthDate);
				dto.setTel(tel);
				dto.setEmail(email);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return dto;
	}

	@Override
	public int update(String userId, String password, String tel, String email) {
		int resultRow = 0;
		PreparedStatement pstmt = null;
		String queryStr = " UPDATE user "
				+ " SET password = ?, tel = ?, email = ? "
				+ " WHERE userId = ? ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setString(1, password);
			pstmt.setString(2, tel);
			pstmt.setString(3, email);
			pstmt.setString(4, userId);
			resultRow = pstmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return resultRow;
	}

	@Override
	public int delete(String userId, String password) {
		int resultRow = 0;
		String queryStr = " DELETE FROM user WHERE userId = ? AND password = ? ";
		PreparedStatement pstmt = null;
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setString(1, userId);
			pstmt.setString(2, password);
			resultRow = pstmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return resultRow;
	}

	@Override
	public UserDTO select(int targetId) {
		UserDTO dto = new UserDTO();
		String queryStr = " SELECT * FROM user WHERE id = ? ";
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, targetId);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String userId = rs.getString("userId");
				String password = rs.getString("password");
				String birthDate = rs.getString("birthDate");
				String tel = rs.getString("tel");
				String email = rs.getString("email");
				
				dto.setId(id);
				dto.setUserId(userId);
				dto.setPassword(password);
				dto.setBirthDate(birthDate);
				dto.setTel(tel);
				dto.setEmail(email);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return dto;
	}

} // end of class

```
</details>

<details markdown="1">
<summary>SeatDAO.java</summary>

```java
package com.cgv.dao;

import java.sql.Connection;

import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import com.cgv.dto.SeatDTO;
import com.cgv.utils.DBHelper;

public class SeatDAO implements ISeatDAO{
	
	private Connection conn;
	
	public SeatDAO() {
		conn = DBHelper.getInstance().getConnection();
	}
	
	@Override
	public ArrayList<SeatDTO> select(int targetMovieId) {
		ArrayList<SeatDTO> list = new ArrayList<>();
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		String queryStr = " SELECT * FROM seat WHERE isChecked = 1 AND movieId = ? ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, targetMovieId);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String name = rs.getString("name");
				int isChecked = rs.getInt("isChecked");
				int subSection = rs.getInt("subSection");
				int movieId = rs.getInt("movieId");
				
				SeatDTO dto = new SeatDTO(id, name, isChecked, subSection, movieId);
				
				list.add(dto);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return list;
	}

	@Override
	public SeatDTO select(String targetName, int targetId) {
		SeatDTO dto = new SeatDTO();
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		String queryStr = " SELECT * FROM seat WHERE name = ? AND movieId = ? ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setString(1, targetName);
			pstmt.setInt(2, targetId);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String name = rs.getString("name");
				int isChecked = rs.getInt("isChecked");
				int subSection = rs.getInt("subSection");
				int movieId = rs.getInt("movieId");
				dto.setId(id);
				dto.setName(name);
				dto.setChecked(isChecked);
				dto.setSubSection(subSection);
				dto.setMovieId(movieId);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return dto;
	}

	@Override
	public int update(String name, int movieId) {
		int resultRow = 0;
		String queryStr = " UPDATE seat "
				+ "set isChecked = 0 "
				+ "WHERE movieId = ? AND name = ? ";
		PreparedStatement pstmt = null;
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, movieId);
			pstmt.setString(2, name);
			resultRow = pstmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		}
		return resultRow;
	}

	@Override
	public SeatDTO selectById(int targetId) {
		SeatDTO dto = new SeatDTO();
		String queryStr = " SELECT * FROM seat WHERE id = ? ";
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, targetId);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String name = rs.getString("name");
				int isChecked = rs.getInt("isChecked");
				int subSection = rs.getInt("subSection");
				int movieId = rs.getInt("movieId");
				
				dto.setId(id);
				dto.setName(name);
				dto.setChecked(isChecked);
				dto.setSubSection(subSection);
				dto.setMovieId(movieId);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return dto;
	}

	@Override
	public int update(int seatId) {
		int resultRow = 0;
		String queryStr = " UPDATE seat "
				+ " set isChecked = 1 "
				+ " WHERE id = ? ";
		PreparedStatement pstmt = null;
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, seatId);
			resultRow = pstmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		}
		return resultRow;
	}
	
} // end of class

```
</details>

<details markdown="1">
<summary>TheaterDAO.java</summary>

```java
package com.cgv.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import com.cgv.dto.TheaterDTO;
import com.cgv.utils.DBHelper;

public class TheaterDAO implements ITheaterDAO{
	
	private Connection conn;
	
	public TheaterDAO() {
		conn = DBHelper.getInstance().getConnection();
	}

	@Override
	public ArrayList<TheaterDTO> select() {
		ArrayList<TheaterDTO> list = new ArrayList<>();
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		String queryStr = " SELECT * FROM theater ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String city = rs.getString("city");
				String name = rs.getString("name");
				
				TheaterDTO dto = new TheaterDTO(id, city, name);
				
				list.add(dto);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return list;
	}

	@Override
	public TheaterDTO select(String targetName) {
		TheaterDTO dto = new TheaterDTO();
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		String queryStr = " SELECT * FROM theater WHERE name = ? ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setString(1, targetName);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String city = rs.getString("city");
				String name = rs.getString("name");
				
				dto.setId(id);
				dto.setCity(city);
				dto.setName(name);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return dto;
	}

	@Override
	public TheaterDTO select(int targetId) {
		TheaterDTO dto = new TheaterDTO();
		PreparedStatement pstmt= null;
		ResultSet rs = null;
		String queryStr = " SELECT * FROM theater WHERE id = ? ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, targetId);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String city = rs.getString("city");
				String name = rs.getString("name");
				
				dto.setId(id);
				dto.setCity(city);
				dto.setName(name);			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return dto;
	}
	
} // end of class

```
</details>

<details markdown="1">
<summary>MovieDAO.java</summary>

```java
package com.cgv.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import com.cgv.dto.MovieDTO;
import com.cgv.utils.DBHelper;

public class MovieDAO implements IMovieDAO{
	
	private Connection conn;
	
	public MovieDAO() {
		conn = DBHelper.getInstance().getConnection();
	}
	
	@Override
	public ArrayList<MovieDTO> select() {
		ArrayList<MovieDTO> list = new ArrayList<>();
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		String queryStr = " SELECT * FROM movie ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String name = rs.getString("name");
				int price = rs.getInt("price");
				String movieRated = rs.getString("movieRated");
				String runningTime = rs.getString("runningTime");
				
				MovieDTO dto = new MovieDTO(id, name, price, movieRated, runningTime);
				
				list.add(dto);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return list;
	}

	@Override
	public MovieDTO select(String targetName) {
		MovieDTO dto = new MovieDTO();
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		String queryStr = " SELECT * FROM movie WHERE name = ? ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setString(1, targetName);
			
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String name = rs.getString("name");
				int price = rs.getInt("price");
				String movieRated = rs.getString("movieRated");
				String runningTime = rs.getString("runningTime");
				
				dto.setId(id);
				dto.setName(name);
				dto.setPrice(price);
				dto.setMovieRated(movieRated);
				dto.setRunningTime(runningTime);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return dto;
	}

	@Override
	public MovieDTO select(int targetId) {
		MovieDTO dto = new MovieDTO();
		String queryStr = " SELECT * FROM movie WHERE id = ? ";
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, targetId);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String name = rs.getString("name");
				int price = rs.getInt("price");
				String movieRated = rs.getString("movieRated");
				String runningTime = rs.getString("runningTime");
				
				dto.setId(id);
				dto.setName(name);
				dto.setPrice(price);
				dto.setMovieRated(movieRated);
				dto.setRunningTime(runningTime);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return dto;
	}

} // end of class

```
</details>

<details markdown="1">
<summary>TicketDAO.java</summary>

```java
package com.cgv.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import com.cgv.dto.TicketDTO;
import com.cgv.utils.DBHelper;

public class TicketDAO implements ITicketDAO{
	
	private Connection conn;
	
	public TicketDAO() {
		conn = DBHelper.getInstance().getConnection();
	}
	
	@Override
	public ArrayList<TicketDTO> selectByUserId(int userId) {
		ArrayList<TicketDTO> list = new ArrayList<>();
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		String queryStr = " SELECT t.id, t.date, t.startTime, u.username, th.city as city, th.name as theaterName, s.name as seatName, m.name as movieName, m.price as price, m.movieRated as movieRated, m.runningTime as runningTime "
				+ " FROM ticket as t "
				+ " INNER JOIN user as u "
				+ " ON t.userId = u.id "
				+ " INNER JOIN theater as th "
				+ " ON t.theaterId = th.id "
				+ " INNER JOIN movie as m "
				+ " ON t.movieId = m.id "
				+ " INNER JOIN seat as s "
				+ " ON t.seatId = s.id "
				+ " WHERE t.userId = ? ";
			
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, userId);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				TicketDTO dto = new TicketDTO();
				int id = rs.getInt("id");
				String date = rs.getString("date");
				String startTime = rs.getString("startTime");
				String username = rs.getString("username");
				String city = rs.getString("city");
				String theaterName = rs.getString("theaterName");
				String seatName = rs.getString("seatName");
				String movieName = rs.getString("movieName");
				int price = rs.getInt("price");
				String movieRated = rs.getString("movieRated");
				String runningTime = rs.getString("runningTime");
				
				dto.setId(id);
				dto.setDate(date);
				dto.setStartTime(startTime);
				dto.setUsername(username);
				dto.setCity(city);
				dto.setTheaterName(theaterName);
				dto.setSeatName(seatName);
				dto.setMovieName(movieName);
				dto.setPrice(price);
				dto.setMovieRated(movieRated);
				dto.setRunningTime(runningTime);
				
				list.add(dto);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return list;
	}

	@Override
	public TicketDTO selectOne(int userId, int seatId) {
		TicketDTO dto = new TicketDTO();
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		String queryStr = " SELECT t.id, t.date, t.startTime, u.username, th.city as city, th.name as theaterName, s.name as seatName, m.name as movieName, m.price as price, m.movieRated as movieRated, m.runningTime as runningTime "
				+ " FROM ticket as t "
				+ " INNER JOIN user as u "
				+ " ON t.userId = u.id "
				+ " INNER JOIN theater as th "
				+ " ON t.theaterId = th.id "
				+ " INNER JOIN movie as m "
				+ " ON t.movieId = m.id "
				+ " INNER JOIN seat as s "
				+ " ON t.seatId = s.id "
				+ " WHERE t.userId = ? AND t.seatId = ? ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, userId);
			pstmt.setInt(2, seatId);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String date = rs.getString("date");
				String startTime = rs.getString("startTime");
				String username = rs.getString("username");
				String city = rs.getString("city");
				String theaterName = rs.getString("theaterName");
				String seatName = rs.getString("seatName");
				String movieName = rs.getString("movieName");
				int price = rs.getInt("price");
				String movieRated = rs.getString("movieRated");
				String runningTime = rs.getString("runningTime");
				
				dto.setId(id);
				dto.setDate(date);
				dto.setStartTime(startTime);
				dto.setUsername(username);
				dto.setCity(city);
				dto.setTheaterName(theaterName);
				dto.setSeatName(seatName);
				dto.setMovieName(movieName);
				dto.setPrice(price);
				dto.setMovieRated(movieRated);
				dto.setRunningTime(runningTime);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return dto;
	}

	@Override
	public int delete(int ticketId) {
		int resultRow = 0;
		PreparedStatement pstmt = null;
		String queryStr = " DELETE FROM ticket WHERE id = ? ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, ticketId);
			resultRow = pstmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return resultRow;
	}

	@Override
	public int insert(TicketDTO ticket) {
		int resultRow = 0;
		PreparedStatement pstmt = null;
		String queryStr = " INSERT INTO ticket(`date`, startTime, userId, theaterId, movieId, seatId) "
				+ " VALUES "
				+ "	(?, ?, ?, ?, ?, ?) ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setString(1, ticket.getDate());
			pstmt.setString(2, ticket.getStartTime());
			pstmt.setInt(3, ticket.getUserId());
			pstmt.setInt(4, ticket.getTheaterId());
			pstmt.setInt(5, ticket.getMovieId());
			pstmt.setInt(6, ticket.getSeatId());
			resultRow = pstmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return resultRow;
	}

	@Override
	public TicketDTO selectOne(int ticketId) {
		TicketDTO dto = new TicketDTO();
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		String queryStr = " SELECT * FROM ticket WHERE id = ? ";
		
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, ticketId);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				int id = rs.getInt("id");
				String date = rs.getString("date");
				String startTime = rs.getString("startTime");
				int userId = rs.getInt("userId");
				int theaterId = rs.getInt("theaterId");
				int movieId = rs.getInt("movieId");
				int seatId = rs.getInt("seatId");
				
				dto.setId(id);
				dto.setDate(date);
				dto.setStartTime(startTime);
				dto.setUserId(userId);
				dto.setTheaterId(theaterId);
				dto.setMovieId(movieId);
				dto.setSeatId(seatId);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		}
		return dto;
	}

} // end of class

```
</details>