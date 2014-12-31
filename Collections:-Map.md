          * dodawanie elementow do mapy (takze pustej):
      
                List<B> bs = bDao.getList();
		Map<Integer, List<B>> bMap = new HashMap<Integer, List<B>>();
		for (B b : bs) {
			if (task.getId().equals(b.getTask().getId())) {
				if (!bMap.containsKey(b.getCompetence().getId())) {
					bMap.put(b.getCompetence().getId(), new ArrayList<Br>());
				}
				bMap.get(b.getCompetence().getId()).add(b);
			}
		}