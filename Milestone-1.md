## TODOs

### Wiki/Docs
- [ ] Add use case diagram (at least two user roles)
- [ ] Add class diagram:
  - [x] Classes:
    - [x] Hero
    - [x] Monster
    - [x] Quest
    - [x] Skill
    - [x] Class associations

### Implementation
- [x] Classes:
  - [x] Hero - _Metodej Klang_
  - [x] Monster - _Jakub Strmen_
  - [x] Quest - _Vojta Krajnansky_
  - [x] Skill - _Michal Pavuk_

- [ ] DAO Layer Interface

- [ ] JPA Implementation of the DAO Classes (CRUD)
  - [ ] Hero - _Vojta Krajnansky_
  - [ ] Monster Type - _Michal Pavúk_
  - [ ] Customer Request - _unassigned_
  - [ ] Completed Job - _unassigned_

- [ ] Unit tests for DAO Classes (in-memory DB)
  - [ ] Hero - _Michal Pavúk_
  - [ ] Monster Type - _unassigned_
  - [ ] Customer Request - _unassigned_
  - [ ] Completed Job - _unassigned_

## Notes

Every team member should work with different entities on different parts of the project (e.g. member 1 will create implementation of DAO for entity A, but member 2 will create unit test for entity A).

In every class there will  be javadoc @author with the name of the class author.

The project needs to be buildable using maven both on Windows and Linux.