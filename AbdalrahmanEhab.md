# Abdalrahman Ehab - 500 Days of Software

## Day 1

- Learned Spring Security filter chain internals (DelegatingFilterProxy, CsrfFilter, stateless vs stateful sessions)
[lecture -1](https://www.youtube.com/watch?v=XosclYEA6GI&list=PLchS000MeasykSXFB0Knu8-dMpnVBcWkq).

## Day 2

- finshed last hour of the lecture and learned the full archticture of authorization filter

## Day 3

- finshed JWT and Oauth2.0 archticture and Internal Configuration

## Day 4 (21/11)
- finshed second lecture and learned OIDC and the SSL flow 
- Implemented JWT config, JwtService, CustomUserDetailsService, and JwtAuthenticationFilter - [Link](https://github.com/abdalrahmanehab/spring-commerce/compare/main...feat/security-jwt)

## Day 5 (22/11)
- Finished the JWT security [PR](https://github.com/abdalrahmanehab/spring-commerce/pull/8): added login, user endpoints, role-based rules, and IDOR checks, tested in Postman, and merged into main

## Day 6 (23/11)
- Revised Spring Security and JWT in depth, focusing on interview topics
- Planned the next steps for spring-commerce: pagination, N+1 fix, testing, concurrency and Docker

## Day 7 (24/11)
- Added DTO validation to spring-commerce (cart quantity and price limits)
- Added optimistic locking (@Version) to Product and Order
- Moved ProductRepository to Spring Data JPA and updated the Liquibase migrations

## Day 8 (25/11)
- Started contributing to Apache Fineract (FINERACT-3254)
- Studied how QueryDSL is used in the codebase

## Day 9 (26/11)
- Moved retrieveAllActiveAdHocQuery from native SQL to QueryDSL (SQLQueryFactory)
- Added PostgreSQL and MySQL unit tests and ran Spotless
- Opened the FINERACT-3254 pull request

## Day 10 (27/11)
- Fixed review comments, merged [FINERACT-3254](https://issues.apache.org/jira/browse/FINERACT-3254) ([PR #7062](https://github.com/apache/fineract/pull/7062))
- Started [FINERACT-3268](https://issues.apache.org/jira/browse/FINERACT-3268) QueryDSL migration

## Day 11 (02/12 - 03/12)
- Migrated getImports to QueryDSL
- Opened and merged Apache Fineract [PR #7147](https://github.com/apache/fineract/pull/7147)

## Day 12 (04/12)
- Implemented product pagination and sorting - [Link](https://github.com/abdalrahmanehab/spring-commerce/tree/feat/pagination)

## Day 13 (05/12)
- Added QueryDSL dynamic product filtering
- Merged the [pagination PR](https://github.com/abdalrahmanehab/spring-commerce/pull/10) into main
- Reviewed JPA notes and N+1

## Day 14 (08/12)

- Moved the query to QueryDSL in [FINERACT-3244](https://issues.apache.org/jira/browse/FINERACT-3244)
- Wrote PostgreSQL and MySQL tests

## Day 15 (09/12)

- Merged [PR #7267](https://github.com/apache/fineract/pull/7267) - my third merged PR

## Day 16 (10/12)

- Added Swagger endpoints to spring-commerce
- Rewrote the README and cleaned Postman

## Day 17 (14/12)

- watched [Mockito and Junit Lec](https://youtu.be/zK1O8pIx_oM?si=I23kM8Lftpi9nPce)
- Fixed the merge conflict and rebased on develop

## Day 18 (16/12)

- Solved [Course Schedule](https://leetcode.com/problems/course-schedule/) and reviewed Graph theory DFS basics
- Wrote OrderServiceImplTest

## Day 19 (17/12)

- Merged [PR #7332](https://github.com/apache/fineract/pull/7332) - my fourth merged PR
- Solved [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)
- Wrote CartServiceImplTest

## Day 20 (18/12)

- Worked on [PR #12](https://github.com/abdalrahmanehab/spring-commerce/pull/12) - finished the unit tests for services 