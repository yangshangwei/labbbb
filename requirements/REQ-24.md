---
affected_release_ids: []
fixed_release_ids: []
id: "01a225e4-3e8f-7839-aff0-e96b5d246094"
project_ids: ["e4fca292-efe2-423c-a534-aca205260780"]
reference_ids: []
source_issue_id: "01a225e4-3e82-7e9e-a54a-ea0a11921ed6"
target_release_ids: []
title: "确认项目使用的 Spring Boot 版本"
type: "requirement"
---

# 确认项目使用的 Spring Boot 版本

## User request
这个项目用的 Spring Boot 的版本是多少？

## Context
- 根 `pom.xml` 使用 `org.springframework.boot:spring-boot-starter-parent` 作为父 POM，版本为 `2.6.3`。
- 根 `pom.xml` 同时定义了属性 `<spring-boot.version>2.6.3</spring-boot.version>`。

## Result
- 项目使用的 Spring Boot 版本是 `2.6.3`。
- 已核对 `pom.xml:15-19`：父 POM `org.springframework.boot:spring-boot-starter-parent` 的版本为 `2.6.3`；`pom.xml:29` 的属性 `spring-boot.version` 同为 `2.6.3`。
