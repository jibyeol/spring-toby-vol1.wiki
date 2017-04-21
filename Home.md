# 1장. 오브젝트와 의존관계
스프링은 자바(객체지향 프로그래밍이 가능한 언어)를 기반으로 한 기술이다.
* 디자인 패턴 : 재활용 가능한 설계
* 리팩토링 : 깔끔한 구조가 지속적으로 개선해 나가는 작업
* 단위 테스트 : 오브젝트가 개대한 대로 동작하고 있는지 효과적으로 검증
## 1.1 초난감 DAO
DAO(Data Access Object) : DB를 사용해 데이터를 조회하거나 조작하는 기능을 전담하다록 만든 오브젝트
```
package com.gstar.springbook.user.dao;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import com.gstar.springbook.user.domain.User;

public class UserDao {

	public void add(User user) throws ClassNotFoundException, SQLException {
		Class.forName("com.mysql.jdbc.Driver");
		Connection c = DriverManager.getConnection("jdbc:mysql://localhost/toby_spring", "spring", "book");
		PreparedStatement ps = c.prepareStatement("insert into users(id, name, password) values(?, ?, ?)");;
		ps.setString(1, user.getId());
		ps.setString(2, user.getName());
		ps.setString(3, user.getPassword());
		
		ps.executeUpdate();
		
		ps.close();
		c.close();
	}
	
	public User get(String id) throws ClassNotFoundException, SQLException {
		Class.forName("com.mysql.jdbc.Driver");
		Connection c = DriverManager.getConnection("jdbc:mysql://localhost/toby_spring", "spring", "book");
		PreparedStatement ps = c.prepareStatement("select * from users where id = ?");
		ps.setString(1, id);
		ResultSet rs = ps.executeQuery();
		rs.next();
		User user = new User();
		user.setId(rs.getString("id"));
		user.setName(rs.getString("name"));
		user.setPassword(rs.getString("password"));
		rs.close();
		ps.close();
		c.close();
		return user;
	}
	
	public static void main(String[] args) throws ClassNotFoundException, SQLException {
		UserDao dao = new UserDao();
		
		User user = new User();
		user.setId("cjfrtt1234");
		user.setName("김지별");
		user.setPassword("password");
		
		dao.add(user);
		
		System.out.println(user.getId() + "등록 성공");
		
		User user2 = dao.get(user.getId());
		System.out.println(user2.getId());
		System.out.println(user2.getName());
		System.out.println(user2.getPassword());
		
		System.out.println(user2.getId() + "조회 성공");
	}
}
```
* 매우 복잡함

## 1.2 DAO의 분리
### 1.2.1 관심사의 분리
관심이 같은 것 끼리는 모으고, 관심이 다른 것은 따로 떨어져 있게 하는 것

#### UserDao의 관심사항
1. 커넥션 : 어떤 DB, 어떤 Driver, 로그인 정보 ...
2. SQL 문장을 담을 Statement를 만들고 실행
3. 사용한 리소스 반환
--> DAO가 많아지면 중복이 많아짐 : 스파게티 코드

* getConnection() 메소드 추출해서 중복을 제거
```
	private Connection getConnection() throws ClassNotFoundException, SQLException{
		Class.forName("com.mysql.jdbc.Driver");
		Connection c = DriverManager.getConnection("jdbc:mysql://localhost/toby_spring", "spring", "book");
		return c;
	}
```
--> 리팩토링중 메소드 추출(extract method) 기법이라고 부름

### 1.2.3 DB 커넥션 만들기의 독립
다른 커넥션을 사용하는 클래스가 각각 필요하다면?
#### 상속을 통한 확장
getConnection()을 추상 메소드로 만듦.
```
	abstract public Connection getConnection() throws ClassNotFoundException, SQLException;
```
```
public class NUserDao extends UserDao {

	@Override
	public Connection getConnection() throws ClassNotFoundException, SQLException {
		Class.forName("com.mysql.jdbc.Driver");
		return DriverManager.getConnection("jdbc:mysql://localhost/toby_spring", "spring", "book");
	}
}
```
새로운 DB 연결 방법을 적용해야 할 때는 UserDao를 상속을 통해 확장해주면 된다.

* Template Method Pattern : 슈퍼클래스에 기본적인 로직의 흐름을 만들고, 그 기능의 일부를 추상 메소드나 오버라이딩이 가능한 protected 메소드 등으로 만든 뒤 서브클래스에서 이런 메소드를 필요에 맞게 구현하여 사용하는 디자인 패턴
* Factory Method Pattern : 서브 클래스에서 구체적인 오브젝트 생성하는 디자인 패턴

## 1.3 DAO의 확장
변화의 성격이 다른 것을 분리해서, 서로 영향을 주지 않은 채로 각각 필요한 시점에 독립적으로 변경할 수 있게 해야한다.

### 1.3.1 클래스의 분리
SimpleConnectionMaker라는 새로운 클래스를 만들어서 분리
```
public class UserDao {
	
	private SimpleConnectionMaker simpleConnectionMaker;
	
	public UserDao (){
		simpleConnectionMaker = new SimpleConnectionMaker();
	}
...
}
```
```
public class SimpleConnectionMaker {

	public Connection makeNewConnection() throws ClassNotFoundException, SQLException {
		Class.forName("com.mysql.jdbc.Driver");
		return DriverManager.getConnection("jdbc:mysql://localhost/toby_spring", "spring", "book");
	}

}
```
--> 또다시 컨넥션을 바꿀 수 없게 되었다.

### 1.3.2 인터페이스의 도입
```
public interface ConnectionMaker {
	Connection makeNewConnection() throws ClassNotFoundException, SQLException ;
}
```
```
public class NConnectionMaker implements ConnectionMaker {
	@Override
	public Connection makeNewConnection() throws ClassNotFoundException, SQLException {
		Class.forName("com.mysql.jdbc.Driver");
		return DriverManager.getConnection("jdbc:mysql://localhost/toby_spring", "spring", "book");
	}
}
```
```
public class UserDao {
	
	private ConnectionMaker connectionMaker;
	
	public UserDao (){
		connectionMaker = new NConnectionMaker();
	}
...
}
```

### 1.3.3 관계설정 책임의 분리
인터페이스를 도입했지만, 생성자에서 객체를 생성할 때, 구체적인 정보가 드러난다.
* 클래스가 아닌 오브젝트와 오브젝트 사이의 관계를 런타임시에 설정해줘야 한다.
* 외부에서 만든 오브젝트를 전달받으려면 메소드 파라미터나 생성자 파라미터를 이용하면 된다.
* 런타임 오브젝트 관계를 갖는 구조로 만들어 주는 게 바로 클라이언트 책임이다. -- main() 메소드가 클라이언트라고 볼 수 있다.

```
	public UserDao (ConnectionMaker connectionMaker){
		this.connectionMaker = connectionMaker;
	}
```
```
public static void main(String[] args) throws ClassNotFoundException, SQLException {
	ConnectionMaker connectionMaker = new NConnectionMaker();
	UserDao dao = new UserDao(connectionMaker);
	...
}
```

### 1.3.4 원칙과 패턴

#### 개방 폐쇄 원칙 (OCP, Open-Closed Principle)
1. 클래스나 모듈은 확장에는 열려 있어야 하고 변경에는 닫혀 있어야 한다.

#### 객체지향 설계 원칙 (SOLID)
* SRP(The Single Responsibility Principle) : 단일 책임 원칙
* OCP(The Open Closed Principle) : 개방 폐쇄 원칙
* LSP(The Liskov Subsititution Principle) : 리스코프 치환 원칙
* ISP(The Interface Segregation Principle) : 인터페이스 분리 원칙
* DIP(The Dependency Inversion Principle) : 의존관계 역전 원칙

#### 높은 응집도와 낮은 결합도 - High Coherence and Low Coupling
1. 높은 응집도 : 하나의 책임, 하나의 일
2. 낮은 결합도 : object 끼리 느슨한 관계

#### 전략 패턴 - Strategy Pattern
* 개방 폐쇄 원칙
* 자신의 기능 맥락에서 필요에 따라 변경이 필요한 알고리즘을 인터페이스를 통해 통째로 외부로 분리시키고, 이를 구현한 구체적인 알고리즘 클래스를 필요에 따라 바꿔서 사용할 수 있게 하는 디자인 패턴

## 1.4 제어의 역전 (IoC)
IoC라는 약자로 많이 사용되는 제어의 역전(Inversion of Control)

### 1.4.1 오브젝트 팩토리
UserDaoTest : UserDao의 기능이 잘 동작하는지 테스트이지만 UserDao가 담당하던 어떤 ConnectionMaker 구현 클래스를 사용할지 경정하는 기능까지 있다. --> 성격이 다른 책임이나 관심사는 분리해야한다.

**팩토리**
```
public class DaoFactory {
	public UserDao userDao(){ // UserDao의 타입을 오브젝트를 어떻게 만들고, 어떻게 준비시킬지를 결정
		UserDao userDao = new UserDao(new DConnectionMaker());
		return userDao;
	}
}
```
```
public class UserDaoTest {
	public static void main(String[] args) throws ClassNotFoundException, SQLException {
		UserDao dao = new DaoFactory().userDao();
```
DaoFactory : 애플리케이션의 컴포넌트 역할을 하는 오브젝트와 애플리케이션의 구조를 결정하는 오브젝트를 분리했다는 장점이 있다.

### 1.4.2 오브젝트 팩토리의 활용
DaoFactory에 userDao() 외의 accountDao(), messageDao() 메소드도 생기면 ConnectionMaker 구현 클래스의 오브젝트를 생성하는 코드다 메소드마다 반복된다.
```
public class DaoFactory {
	public UserDao userDao(){
		UserDao userDao = new UserDao(new DConnectionMaker());
		return userDao;
	}
	public AccountDao accountDao(){
		AccountDao accountDao = new AccountDao(new DConnectionMaker());
		return accountDao;
	}
	public MessageDao messageDao(){
		MessageDao messageDao = new MessageDao(new DConnectionMaker());
		return messageDao;
	}
}
```
ConnectionMaker 구현 클래스르 ㄹ결정하고 오브젝트를 만드는 코드를 별도의 메소드로 뽑아내자
```
public class DaoFactory {
	public UserDao userDao(){
		UserDao userDao = new UserDao(connectionMaker());
		return userDao;
	}
	public AccountDao accountDao(){
		AccountDao accountDao = new AccountDao(connectionMaker());
		return accountDao;
	}
	public MessageDao messageDao(){
		MessageDao messageDao = new MessageDao(connectionMaker());
		return messageDao;
	}
	public ConnectionMaker connectionMaker(){
		return new DConnectionMaker();
	}
}
```

### 1.4.3 제어권의 이전을 통한 제어관계 역전
제어의 역전 : 프로그램의 제어 흐름 구조가 뒤바뀌는 것

모든 오브젝트는 위임받은 제어 권한을 갖는 특별한 오브젝트에 의해 결정되고 생성된다.

* (위에서 했던)템플릿 메소드 패턴 : getConnection()을 구현하지만, 언제 어떻게 사용될지는 모른다.
* 프레임워크 : 애플리케이션 코드가 프레임워크에 의해서 사용된다. -> 분명한 제어의 역전 개념이 적용되어 있어야 한다.

UserDao와 ConnectionMaker의 구현체를 생성하는 책임도 DaoFactory가 맡고 있다. 이것이 제어의 역전(IoC)이 일어난 상황이다.

IoC를 적용함으로써 설계가 깔끔해지고 유연성이 증가하며 확장성이 좋아지기 때문에 필요할 때면 IoC 스타일의 설계와 코드를 만들어 사용하면 된다.

제어의 역전에서는 애플리케이션 컴포넌트의 생성, 관계설정, 사용, 생명주기 관리 등을 관장하는 존재가 필요하다.

## 1.5 스프링의 IoC

### 1.5.1 오브젝트 팩토리를 이용한 스프링 IoC
#### 애플리케이션 컨텍스트와 설정정보
* 빈(bean) : 스프링이 제어권을 가지고 직접 만들고 관계를 부여하는 오브젝트
* 스프링 빈 : 스프링 컨테이너가 생성과 관계설정, 사용 등을 제어해주는 제어의 역전이 적용된 오브젝트
* 빈 팩토리(bean fac4tory) = 애플리케이션 컨텍스트(application context) : 빈의 생성과 관계설정 같은 제어를 담당하는 IoC 오브젝트 -> 설정정보를 담고 있는 무언가를 가져와 이를 활용하는 범용적인 IoC 엔진 같은 것

```
@Configuration	// 스프링이 빈 팩토리를 위한 오브젝트 설정을 담당하는 
		// 클래스라고 인식할 수 있도록 이 애노테이션 추가함
		// 
		// 애플리케이션 컨텍스트 또는 빈 팩도리가 사용할 설정정보라는 표시
public class DaoFactory {
	@Bean	// 오브젝트 생성을 담당하는 IoC용 메소드라는 표시
	public UserDao userDao(){
		UserDao userDao = new UserDao(connectionMaker());
		return userDao;
	}
	@Bean
	public ConnectionMaker connectionMaker(){
		return new DConnectionMaker();
	}	
}
```
```
public class UserDaoTest {
	public static void main(String[] args) throws ClassNotFoundException, SQLException {
		ApplicationContext context = new AnnotationConfigApplicationContext(DaoFactory.class);
		UserDao dao = context.getBean("userDao", UserDao.class);
```

### 1.5.2 애플리케이션 컨텍스트의 동작방식
1. Client가 ApplicationContext에게 "userDao"를 요청
2. ApplicationContext는 userDao를 조회
3. 없으면 DaoFactory에게 생성요청 후, DaoFactory는 ApplicationContext에 등록
4. Client는 ApplicationContext로 부터 받은 UserDao를 가져다 사용

애플리케이션 컨텍스트는 ApplicationContext 인터페이스를 구현하는데, ApplicationContext는 빈팩도리가 구현하는 BeanFactory 인터페이스를 상속하므로 애플리케이션 컨텍스트는 일종의 빈팩토리인 셈이다.

#### - 클라이언트는 구체적인 팩토리 클래스를 알 필요가 없다.
오브젝트 팩토리가 아무리 많아져도 이를 알아야 하거나 직접 사용할 필요가 없다. XML 처럼 단순한 방법을 사용해 애플리케이션 컨텍스트가 사용할 IoC 설정정보를 만들 수도 있다.

#### - 애플리케이션 컨텍스트는 종합 IoC 서비스를 제공해준다.
오브젝트 생성, 다른 오브젝트와의 관계설정 / 오브젝트가 만들어지는 방식, 시점, 전략 / 자동생성, 오브젝트에 대한 후처리, 정보의 조합, 설정 방식의 다변화, 인터셉팅 등등

#### - 애플리케이션 컨텍스트는 빈을 검색하는 다양한 방법을 제공한다.
이름, 타입, 특별한 애노테이션으로도 검색가능하다.

### 1.5.3 스프링 IoC의 용어 정리
1. Bean : 스프링 IoC 방식으로 관리하는 오브젝트 중에서 스프링이 직접 생성과 제어를 담당하는 오브젝트
2. Bean Factory : 스프링 IoC를 담당하는 핵심 컨테이너 - 빈 등록, 생성, 조회, 돌려줌, 그 외 부가적인 빈 관리하는 기능 담당
3. Application Context : 빈 팩토리를 확장한 IoC 컨테이너 - Bean Factory와  기능은 동일하다. 여기에 각종 부가 서비스를 추가로 제공한다. 애플리케이션 지원 기능을 포함한 것이라고 생각하면 된다. (ApplicationContext는 BeanFactory를 상속함)
4. Configuration Metadata : Application Context 또는 Bean Factory가 IoC를 적용하기 위해 사용되는 configuration. 대부분 IoC 컨테이너에 의해 관리되는 애플리케이션 오브젝트를 생성하고 구성할 떄 사용됨. 애플리케이션의 형상정보, 애플리케이션의 전체 그림이 그려진 청사진(blueprints)라고도 한다.
5. Container 또는 IoC Container : IoC 방식으로 빈을 관리한다는 의미에서 Application Context나 Bean Factory를 Container 또는 IoC Container라고도 한다. 
6. Spring Framework : IoC Container, Application Context를 포함해서 Spring이 제공하는 모든 기능을 통틀어 말할 때 사용한다.

## 1.6 싱글톤 레지스트리와 오브젝트 스코프
```
		DaoFactory factory = new DaoFactory();
		UserDao dao1ByFactory = factory.userDao();
		UserDao dao2ByFactory = factory.userDao();
		
		System.out.println(dao1ByFactory);
		System.out.println(dao2ByFactory);
		
		ApplicationContext context = new AnnotationConfigApplicationContext(DaoFactory.class);
		UserDao dao1ByContext = context.getBean("userDao", UserDao.class);
		UserDao dao2ByContext = context.getBean("userDao", UserDao.class);

		System.out.println(dao1ByContext);
		System.out.println(dao2ByContext);
```
**result**
```
com.gstar.springbook.user.dao.UserDao@66d3c617
com.gstar.springbook.user.dao.UserDao@63947c6b

com.gstar.springbook.user.dao.UserDao@631330c
com.gstar.springbook.user.dao.UserDao@631330c
```
Spring Context로부터 가져온 오브젝트는 동일하다는 것을 알 수 있다.

### 1.6.1 싱글톤 레지스트리로서의 애플리케이션 컨텍스트
Application Context는 오브젝트 팩토리와 비슷한 방식으로 동작하는 IoC 컨테이너다. 그러면서 컨텍스트는 싱글톤을 저장하고 관리하는 Singleton registry이기도 하다.

#### 서버 애플리케이션과 싱글톤
싱글톤으로 빈을 만드는 이유는 스프링이 적용되는 대상이 주로 서버환경이기 때문이다. 요청올때마다 오브젝트를 생성하면 부하가 걸리면 서버가 감당하기 힘들다.

#### 싱글톤 패턴의 한계
* private 생성자를 갖고 있기 때문에 상속할 수 없다.
* 싱글톤은 테스트하기가 힘들다.
* 서버환경에서는 싱글톤이 하나만 만들어지는 것을 보장하지 못한다. : 여러 개의 JVM에 분산돼서 설치되는 경우에도 독립적으로 생기기 때문에 싱글톤으로서의 가치가 떨어진다.
* 싱글톤의 사용은 전역 상태를 만들 수 있기 때문에 바람직하지 못하다.

#### Singleton registry
private 생성자,  static 메소드를 사용하지 않은 평범한 클래스를 싱글톤으로 활용하게 해준다. 스프링이 지지하는 객체지향적인 설계 방식과 원칙, 디자인 패턴 등을 적용하는데 아무런 제약이 없다.

### 1.6.2 싱글톤과 오브젝트의 상태
여러 스레드가 동시에 접근해서 사용할 수 있으므로 상태 정보를 내부에 갖고 있지 않은 무상태 방식으로 만들어져야 한다. 요청에 대한 정보나 DB나 서버의 리소스같은 것은 파라미터와 메소드 안에서 사용하는 로컬변수를 이용하자.
```
public class UserDao {
	// 초기에 설정하면 사용 중에는 바뀌지 않는 읽기 전용 인스턴스 변수
	private ConnectionMaker connectionMaker;
	
	// 매번 새로운 값으로 바뀌는 정보를 담는 인스턴스 변수
	// 심각한 문제가 발생한다. -- 어디서든 값을 바꿀 수 있음.
	private Connection c;
	private User user;

	public User get(String id) throws ClassNotFoundException, SQLException {
		this.c = connectionMaker.makeNewConnection();
		PreparedStatement ps = c.prepareStatement("select * from users where id = ?");
		ps.setString(1, id);
		ResultSet rs = ps.executeQuery();
		rs.next();
		user.setId(rs.getString("id"));
		user.setName(rs.getString("name"));
		user.setPassword(rs.getString("password"));
		rs.close();
		ps.close();
		c.close();
		return user;
	}
...
}
```

### 1.6.3 스프링 빈의 스코프
스프링 빈의 기본 스코프는 싱글톤이다.

경우에 따라서 싱글톤 외의 스코프를 갖을 수 있다.
* prototype scope : 컨테이너에 빈을 요청할 때마다 매번 새로운 오브젝트를 만들어준다.
* request scope : HTTP 요청이 생길 때마다 생성된다.
* session scope : 웹 세션과 스코프가 유사하다.

## 1.7 의존관계 주입(DI)

### 1.7.1 제어의 역전(IoC)과 의존관계 주입
IoC 컨테이너 : 객체를 생성하고 관계를 맺어주는 등의 작업

의존관계 주입(Dependency Injection)

### 1.7.2 런타임 의존관계 설정
#### 의존관계
의존관계에 있다고 말할 때는 항상 방향성을 부여해야한다. 의존한다는 것은 영향을 미친다는 뜻이다.

#### UserDao의 의존관계
UserDao는 (I)ConnectionMaker에 의존하고 있는 형태다. 인터페이스에 대해서 의존관계를 만들어두면 구현 클래스와의 관계는 느슨해지면서 변화에 영향을 덜 받는 상태가 되는데 이를 결합도가 낮다고 할 수 있다.

DI란 아래 세 가지 조건을 충족하는 작업을 말한다.
1. 클래스 모델이나 코드에는 런타임 시점의 의존관계(인터페이스가 아닌 실제 어떤 구현체와 의존되어있는지)가 드러나지 않는다. 그러기 위해서는 인터페이스에만 의존하고 있어야한다.
2. 런타임 시점의 의존관계는 컨테이너나 팩토리 같은 제 3의 존재가 결정한다.
3. 의존관게는 사용할 오브젝트에 대한 레퍼런스를 외부에 제공(주입)해줌으로써 만들어진다.

런타임 관계를 맺어주는 책임을 지닌 제3의 존재 - DaoFactory, Application Context, Bean Factory, IoC Container

#### UserDao의 의존관계 주입
관계설정 책임 분리 전의 생성자
```
	public UserDao (ConnectionMaker connectionMaker){
		// 둘 사이의 관계를 느슨하게 만들긴 했지만, 구체적인 클래스를 알고 있어야 한다.
		// 런타임시 의존관계가 코드 속에 다 미리 결정되어 있다.
		this.connectionMaker = new DConnectionMaker();
	}
```
```
	public UserDao (ConnectionMaker connectionMaker){
		this.connectionMaker = connectionMaker;
	}
```
주입이라는 건 외부에서 내부로 무엇인가를 넘겨줘야 하는 것인데, 자바에서 오브젝트에 무엇인가 넣어준다는 개념은 메소드를 실행하면서 파라미터로 오브젝트의 레퍼런스를 전달해준느 것이다. -- 생성자 메소드를 이용!

이렇게 DI컨테이너에 의해 런타임 시에 오브젝트를 사용할 수 있도록 그 래퍼런스를 전달받는 과정이 마치 메소드(생성자)를 통해 DI 컨테이너가 UserDao에게 주입해주는 것과 같다고 해서 이를 의존관계 주입이라고 부른다.

스프링 컨테이너의 IoC는 주로 의존관계 주입 또는 DI라는데 초점이 맞춰져있다. 그래서 스프링을 IoC Container, DI Container, DI Framework 라고 부른는 것이다.

### 1.7.3 의존관계 검색과 주입
의존관계를 맺는 방법이 외부로부터 주입이 아니라 스스로 검색을 이용하기 때문에 의존관계 검색(Dependency Lookup:DL)이라고 불리는 것도 있다. 자신이 필요로 하는 의존 오브젝트를 능동적으로 찾는다.
```
	public UserDao (ConnectionMaker connectionMaker){
		DaoFactory daoFactory = new DaoFactory();
		this.connectionMaker = daoFactory.connectionMaker();
	}
```