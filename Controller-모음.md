#### 💻 code

<details markdown="1">
<summary>UserController.java</summary>

```java
package com.cgv.controller;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.ArrayList;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.cgv.dto.TicketDTO;
import com.cgv.dto.UserDTO;
import com.cgv.service.TicketService;
import com.cgv.service.UserService;

@WebServlet("/userController")
public class UserController extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    public UserController() {
        super();
    }

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		response.setCharacterEncoding("UTF-8");
		String action = request.getParameter("action");
		String password = request.getParameter("delete");
		UserService service = new UserService();
		TicketService ticketService = new TicketService();
		if("logout".equals(action)) {
			HttpSession session = request.getSession();
			session.invalidate();
			response.sendRedirect("/myweb/connector?action=index");
		} else if("update".equals(action)) {
			HttpSession session = request.getSession();
			String userId = (String)session.getAttribute("userId");
			ArrayList<TicketDTO> list = ticketService.selectAllTicket(userId);
			request.setAttribute("list", list);
			RequestDispatcher dispatcher = request.getRequestDispatcher("myInfo.jsp");
			dispatcher.forward(request, response);
		} else if("needLogin".equals(action)) {
			response.setContentType("text/html");
			PrintWriter out = response.getWriter();
			out.println("<script>alert('로그인 후 이용이 가능합니다.'); location.href='login.jsp' </script>");
			out.flush();
			response.flushBuffer();
			response.sendRedirect("login.jsp");
		}
		
		if (password != null) {
			String userId = (String)request.getSession().getAttribute("userId");
			int resultRow = service.deleteInfo(userId, password);
			if(resultRow == 1) {
				response.setContentType("text/html");
				PrintWriter out = response.getWriter();
				out.println("<script>alert('탈퇴처리가 정상적으로 완료되었습니다.'); location.href='logout.jsp' </script>");
				out.flush();
				response.flushBuffer();
				response.sendRedirect("index.jsp");
			} else {
				response.setContentType("text/html");
				PrintWriter out = response.getWriter();
				out.println("<script>alert('비밀번호가 틀렸습니다.'); location.href='deleteAccount.jsp' </script>");
				out.flush();
				response.flushBuffer();
				response.sendRedirect("deleteAccount.jsp");
			}
		}
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		response.setCharacterEncoding("UTF-8");
		UserService service = new UserService();
		String action = request.getParameter("action");
		
		if("login".equals(action)) {
			String userId = request.getParameter("username");
			String userPw = request.getParameter("password");
			UserDTO dto = service.loginCheck(userId, userPw);
			request.setAttribute("userDto", dto);
			RequestDispatcher dispatcher = request.getRequestDispatcher("login.jsp");
			dispatcher.forward(request, response);
		} else if("signUp".equals(action)) {
			String username = request.getParameter("username");
			String userId = request.getParameter("userId");
			String password = request.getParameter("password");
			String birthDate = request.getParameter("birthDate");
			String tel = request.getParameter("tel");
			String email = request.getParameter("email");
			
			UserDTO insertDto = new UserDTO(userId, password, username, birthDate, tel, email);
			
			int result = service.signUp(insertDto);
			if(result == 1) {
				response.setContentType("text/html");
				PrintWriter out = response.getWriter();
				out.println("<script>alert('회원가입에 성공했습니다.'); location.href='login.jsp' </script>");
				out.flush();
				response.flushBuffer();
				response.sendRedirect("login.jsp");
			} else {
				UserDTO dto = service.selectByUserId(userId);
				if(dto.getUserId().equals(userId)) {
					response.setContentType("text/html");
					PrintWriter out = response.getWriter();
					out.println("<script>alert('중복된 아이디가 존재합니다.'); location.href='signUp.jsp' </script>");
					out.flush();
					response.flushBuffer();
					response.sendRedirect("signUp.jsp");
				} else {
					response.setContentType("text/html");
					PrintWriter out = response.getWriter();
					out.println("<script>alert('회원가입에 실패했습니다.'); location.href='signUp.jsp' </script>");
					out.flush();
					response.flushBuffer();
					response.sendRedirect("signUp.jsp");
				}
			}
		} else if ("update".equals(action)) {
			String userId = (String)request.getSession().getAttribute("userId");
			String password = request.getParameter("password");
			String tel = request.getParameter("tel");
			String email = request.getParameter("email");
			service.updateInfo(userId, password, tel, email);
			response.setContentType("text/html");
			PrintWriter out = response.getWriter();
			HttpSession session = request.getSession();
			session.invalidate();
			out.println("<script>alert('정보 수정에 성공했습니다. 다시 로그인 해주세요.'); location.href='login.jsp' </script>");
			out.flush();
			response.flushBuffer();
			response.sendRedirect("index.jsp");
		}
		
	} // end of post

}

```
</details>

<details markdown="1">
<summary>ticketController.java</summary>

```java
package com.cgv.controller;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.ArrayList;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.cgv.dao.UserDAO;
import com.cgv.dao.SeatDAO;
import com.cgv.dto.MovieDTO;
import com.cgv.dto.SeatDTO;
import com.cgv.dto.TheaterDTO;
import com.cgv.dto.TicketDTO;
import com.cgv.service.MovieService;
import com.cgv.service.SeatService;
import com.cgv.service.TheaterService;
import com.cgv.service.TicketService;

@WebServlet("/ticketController")
public class TicketController extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    public TicketController() {
    }

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		response.setCharacterEncoding("UTF-8");
		String action = request.getParameter("action");
		MovieService movieService = new MovieService();
		TheaterService theaterService = new TheaterService();
		SeatService seatService = new SeatService();
		TicketService ticketService = new TicketService();
		
		if("needLogin".equals(action)) {
			response.setContentType("text/html");
			PrintWriter out = response.getWriter();
			out.println("<script>alert('로그인 후 이용이 가능합니다.'); location.href='login.jsp' </script>");
			out.flush();
			response.flushBuffer();
			response.sendRedirect("login.jsp");
		} else if("ticketing".equals(action)) {
			ArrayList<MovieDTO> movieList = movieService.selectAll();
			ArrayList<TheaterDTO> theaterList = theaterService.selectAll();
			
			request.setAttribute("movieList", movieList);
			request.setAttribute("theaterList", theaterList);
			RequestDispatcher dispatcher = request.getRequestDispatcher("ticketing.jsp");
			dispatcher.forward(request, response);
		} else if("delete".equals(action)) {
			String ticketId = request.getParameter("ticketId");
			ticketService.deleteTicket(Integer.parseInt(ticketId));
			
			HttpSession session = request.getSession();
			String userId = (String)session.getAttribute("userId");
			ArrayList<TicketDTO> list = ticketService.selectAllTicket(userId);
			request.setAttribute("list", list);
			RequestDispatcher dispatcher = request.getRequestDispatcher("myInfo.jsp");
			dispatcher.forward(request, response);
		}
		
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		response.setCharacterEncoding("UTF-8");
		String action = request.getParameter("action");
		MovieService movieService = new MovieService();
		SeatService seatService = new SeatService();
		TicketService ticketService = new TicketService();
		
		if("choiceSeat".equals(action)) {
			String movie = request.getParameter("movie");
			String theater = request.getParameter("theater");
			String date = request.getParameter("date");
			String startTime = request.getParameter("startTime");
			
			int movieId = movieService.selectByMovieName(movie).getId();
			
			request.setAttribute("movie", movie);
			request.setAttribute("theater", theater);
			request.setAttribute("date", date);
			request.setAttribute("startTime", startTime);
			
			ArrayList<SeatDTO> list = seatService.selectAll(movieId);
			request.setAttribute("list", list);
			
			RequestDispatcher dispatcher = request.getRequestDispatcher("choiceSeat.jsp");
			dispatcher.forward(request, response);
		} else if("insert".equals(action)) {
			HttpSession session = request.getSession();
			String userId = (String)session.getAttribute("userId");
			String movie = request.getParameter("movie");
			String theater = request.getParameter("theater");
			String date = request.getParameter("date");
			String startTime = request.getParameter("startTime");
			String seat = request.getParameter("seat");
			
			TicketDTO result = ticketService.insertTicket(userId, movie, theater, date, startTime, seat);
			if(result.getStartTime() != null) {
				request.setAttribute("ticket", result);
				
				RequestDispatcher dispatcher = request.getRequestDispatcher("showTicket.jsp");
				dispatcher.forward(request, response);
			}
			
		}
	}

} // end of class

```
</details>

<details markdown="1">
<summary>Connector.java</summary>

```java
package com.cgv.controller;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/connector")
public class Connector extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    public Connector() {
    }

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		String action = request.getParameter("action");
		
		if("index".equals(action)) {
			response.sendRedirect("index.jsp");
		} else if("login".equals(action)) {
			response.sendRedirect("login.jsp");
		} else if("signUp".equals(action)) {
			response.sendRedirect("signUp.jsp");
		} else if("delete".equals(action)) {
			response.sendRedirect("deleteAccount.jsp");
		}
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}

```
</details>