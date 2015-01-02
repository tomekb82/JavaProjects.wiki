- wstrzykniecie entityManager:

`@Repository`

`public class UserDao{`

	`@PersistenceContext`

	`private EntityManager entityManager;`

- find:

        Query query = this.entityManager.createQuery("from User u WHERE u.login = :login AND u.active=true",User.class);
	
        query.setParameter("login", login);
	
        return (User) query.getSingleResult();

- findById:

        public User findById(Integer id) {

		return this.entityManager.find(User.class, id);

- findByParam:

        public List<User> getListByR(R r) {
		Query query = this.entityManager.createQuery("from User u WHERE :r IN elements(u.r)",User.class);
		query.setParameter("r", r);
		return query.getResultList();
	}

- getList:

        public List<User> getList() {

		return this.entityManager.createQuery("from User u",User.class).getResultList();

- save:

        save(User user) {
		entityManager.persist(user);

- update:

        update(User user) {
		try {
			if (user.getR()!=null && !user.getR().isEmpty()) {
				HashSet<R> rs = new HashSet<R>();
				for (R r : user.getRs()) {
					rs.add(entityManager.merge(r));
				}
				user.setRs(rs);
			}
		} catch (Exception e) {
			//ignore
		}
		entityManager.merge(user);
	}

- delete:

        delete(User user) {
		entityManager.remove(user);
	}