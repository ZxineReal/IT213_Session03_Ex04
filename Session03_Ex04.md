1. Sơ đồ ASCII luồng ETL
┌───────────────────────────────────────┐
└──────────────────┬────────────────────┘
                   │
                   │ tạo Prompt
                   ▼
┌───────────────────────────────────────┐
│ Prompt + BeanOutputConverter.getFormat│
│                                       │
│ - fullName                            │
│ - phone                               │
│ - email                               │
│ - skills                              │
│ - yearsExperience                     │
└──────────────────┬────────────────────┘
                   │
                   │ LLM API Call
                   ▼
┌───────────────────────────────────────┐
│              ChatModel                │
│     Ollama / OpenAI / OpenRouter      │
└──────────────────┬────────────────────┘
                   │
                   │ JSON
                   ▼
┌───────────────────────────────────────┐
│        BeanOutputConverter            │
│                                       │
│ JSON → CandidateExtraction            │
└──────────────────┬────────────────────┘
                   │
                   │ Transform
                   ▼
┌───────────────────────────────────────┐
│ CandidateExtraction                   │
│                                       │
│ fullName                              │
│ phone                                 │
│ email                                 │
│ skills                                │
│ yearsExperience                       │
└──────────────────┬────────────────────┘
                   │
                   │ Validation
                   ▼
             ┌─────────────┐
             │ Dữ liệu hợp │
             │    lệ?      │
             └──────┬──────┘
                    │
            ┌───────┴──────────┐
            │                  │
           NO                 YES
            │                  │
            ▼                  ▼
┌───────────────────┐  ┌──────────────────────┐
│ Throw Exception   │  │ Candidate Entity     │
│                   │  │                      │
│ Không lưu DB      │  │ mapping dữ liệu      │
└───────────────────┘  └──────────┬───────────┘
                                  │
                                  │ Load
                                  ▼
                       ┌──────────────────────┐
                       │ CandidateRepository  │
                       │      .save()         │
                       └──────────┬───────────┘
                                  │
                            Transaction ngắn
                                  │
                                  ▼
                       ┌──────────────────────┐
                       │     SQL Database     │
                       │                      │
                       │ candidate            │
                       │ candidate_skills     │
                       └──────────────────────┘

Điểm quan trọng trong thiết kế trên là không mở transaction database trong lúc đang chờ LLM trả lời. Transaction chỉ xuất hiện ở bước Load.

2. CandidateExtraction.java
package com.rikkeiacademy.hr.dto;


import java.util.List;


public record CandidateExtraction(
        String fullName,
        String phone,
        String email,
        List<String> skills,
        int yearsExperience
) {
}

Record đóng vai trò DTO trung gian của giai đoạn Transform. Nó không phải JPA Entity và không được lưu trực tiếp xuống database.

Ví dụ dữ liệu sau khi LLM bóc tách:

{
  "fullName": "Nguyen Van An",
  "phone": "0987654321",
  "email": "an.nguyen@gmail.com",
  "skills": [
    "Java",
    "Spring Boot",
    "MySQL",
    "Docker"
  ],
  "yearsExperience": 3
}

Spring AI có thể tạo schema từ Java record/class thông qua BeanOutputConverter, rồi sử dụng schema đó để hướng dẫn LLM trả kết quả phù hợp với Java type.

3. Candidate.java

Ở đây skills là danh sách chuỗi, vì vậy có thể sử dụng @ElementCollection thay vì phải tạo thêm Skill Entity.

package com.rikkeiacademy.hr.entity;
    private List<String> skills = new ArrayList<>();


    @Column(name = "years_experience", nullable = false)
    private int yearsExperience;


    public Candidate() {
    }


    public Candidate(
            String fullName,
            String phone,
            String email,
            List<String> skills,
            int yearsExperience
    ) {
        this.fullName = fullName;
        this.phone = phone;
        this.email = email;
        this.skills = skills != null
                ? new ArrayList<>(skills)
                : new ArrayList<>();
        this.yearsExperience = yearsExperience;
    }


    public Long getId() {
        return id;
    }


    public String getFullName() {
        return fullName;
    }


    public String getPhone() {
        return phone;
    }


    public String getEmail() {
        return email;
    }


    public List<String> getSkills() {
        return skills;
    }


    public int getYearsExperience() {
        return yearsExperience;
    }


    public void setFullName(String fullName) {
        this.fullName = fullName;
    }


    public void setPhone(String phone) {
        this.phone = phone;
    }


    public void setEmail(String email) {
        this.email = email;
    }


    public void setSkills(List<String> skills) {
        this.skills = skills != null
                ? new ArrayList<>(skills)
                : new ArrayList<>();
    }


    public void setYearsExperience(int yearsExperience) {
        this.yearsExperience = yearsExperience;
    }
}

Khi Hibernate tạo schema, về mặt logic chúng ta sẽ có hai bảng:

candidates
------------------------------------------------
id
full_name
phone
email
years_experience




candidate_skills
------------------------------------------------
candidate_id
skill
4. CandidateRepository.java
package com.rikkeiacademy.hr.repository;


import com.rikkeiacademy.hr.entity.Candidate;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;


@Repository
public interface CandidateRepository
        extends JpaRepository<Candidate, Long> {
}

Nhờ kế thừa JpaRepository<Candidate, Long>, module có sẵn các operation như:

save(...)
findById(...)
findAll()
delete(...)

nên không cần tự viết JDBC SQL cho thao tác lưu ứng viên.

5. CandidateETLService.java

Đây là thành phần quan trọng nhất.

Thiết kế dưới đây sử dụng:

ChatModel
        ↓
BeanOutputConverter
        ↓
CandidateExtraction
        ↓
Validation
        ↓
TransactionTemplate
        ↓
Repository.save()

Tức là transaction chỉ bao quanh phần database, không bao quanh network call tới LLM.

package com.rikkeiacademy.hr.service;
            throw new IllegalArgumentException(
                    "Nội dung CV không được để trống"
            );
        }
    }


    /**
     * Validation nghiệp vụ.
     */
    private void validateExtraction(
            CandidateExtraction extraction
    ) {


        /*
         * Validation 1:
         * Họ tên không được rỗng.
         */
        if (extraction.fullName() == null ||
                extraction.fullName().isBlank()) {


            throw new IllegalArgumentException(
                    "Họ tên ứng viên không được để trống"
            );
        }


        /*
         * Validation 2:
         * Email phải tồn tại và đúng format.
         */
        if (extraction.email() == null ||
                extraction.email().isBlank()) {


            throw new IllegalArgumentException(
                    "Email ứng viên không được để trống"
            );
        }


        if (!EMAIL_PATTERN
                .matcher(extraction.email())
                .matches()) {


            throw new IllegalArgumentException(
                    "Email không hợp lệ: "
                            + extraction.email()
            );
        }


        /*
         * Validation 3:
         * Số năm kinh nghiệm không thể âm.
         */
        if (extraction.yearsExperience() < 0) {


            throw new IllegalArgumentException(
                    "Số năm kinh nghiệm phải >= 0"
            );
        }
    }


    private Candidate mapToEntity(
            CandidateExtraction extraction
    ) {


        List<String> skills =
                extraction.skills() == null
                        ? Collections.emptyList()
                        : extraction.skills();


        return new Candidate(
                extraction.fullName().trim(),
                normalize(extraction.phone()),
                extraction.email()
                        .trim()
                        .toLowerCase(),
                skills,
                extraction.yearsExperience()
        );
    }


    private String normalize(String value) {


        if (value == null) {
            return null;
        }


        String normalized = value.trim();


        return normalized.isEmpty()
                ? null
                : normalized;
    }
}

Cách sử dụng BeanOutputConverter phía trên bám theo low-level ChatModel API mà tài liệu Spring AI hiện tại mô tả: tạo converter từ target class, lấy getFormat(), đưa format đó vào PromptTemplate, gọi chatModel.call(...), lấy text từ Generation, rồi gọi convert(...).

6. Ba bước validation nghiệp vụ

Đề yêu cầu tối thiểu hai, nhưng implementation trên thực hiện ba validation chính:

CandidateExtraction
        │
        ├── fullName != null && !blank
        │
        ├── email != null && regex hợp lệ
        │
        └── yearsExperience >= 0

Ví dụ LLM trả:

{
  "fullName": "",
  "phone": "0988888888",
  "email": "abc",
  "skills": ["Java"],
  "yearsExperience": -3
}

Dữ liệu này không được phép đi xuống database.

Đây là nguyên tắc rất quan trọng khi đưa LLM vào hệ thống nghiệp vụ:

LLM Output ≠ Trusted Data

BeanOutputConverter giải quyết vấn đề cấu trúc/type, nhưng không thay thế validation nghiệp vụ. Chính Spring AI cũng cảnh báo structured-output converter không đảm bảo tuyệt đối model sẽ tuân thủ output mong muốn và khuyến nghị ứng dụng thực hiện validation.

7. Vấn đề quan trọng: @Transactional + LLM Call

Giả sử chúng ta viết như sau:

@Transactional
public Candidate processResume(String resumeText) {


    CandidateExtraction extraction =
            callLLM(resumeText);


    validate(extraction);


    return candidateRepository.save(
            mapToEntity(extraction)
    );
}

Nhìn qua có vẻ hợp lý:

BEGIN TRANSACTION


      ↓


Call LLM


      ↓
Validation


      ↓
INSERT Candidate


      ↓


COMMIT

Nhưng trong hệ thống production, đây thường không phải transaction boundary tốt.

8. Trường hợp 1 — LLM call nằm BÊN TRONG @Transactional
@Transactional
┌────────────────────────────────────────────────────┐
│                                                    │
│ BEGIN                                              │
│   │                                                │
│   ├── Call LLM ──────────────── 5s, 10s, 20s...   │
│   │                                                │
│   ├── Parse JSON                                   │
│   │                                                │
│   ├── Validation                                   │
│   │                                                │
│   ├── INSERT candidate                             │
│   │                                                │
│ COMMIT                                             │
│                                                    │
└────────────────────────────────────────────────────┘

Một transaction trong Spring quản lý các resource transaction gắn với luồng thực thi; đối với JDBC transaction manager, tài liệu Spring mô tả JDBC Connection có thể được bind với thread đang thực thi transaction.

Điều đó tạo ra một rủi ro đáng kể nếu transaction bao quanh cả lời gọi mạng chậm.

Ưu điểm

Ưu điểm dễ thấy nhất là code đơn giản:

@Transactional
public Candidate processResume(...) {
    ...
}

Ngoài ra, nếu có nhiều thao tác database:

INSERT candidate
INSERT audit
UPDATE recruitment_statistics

thì nếu thao tác database cuối thất bại, Spring có thể rollback toàn bộ các thay đổi nằm trong cùng physical transaction phù hợp với semantics transaction đang sử dụng. Spring phân biệt logical và physical transaction và cung cấp propagation để điều khiển các boundary này.

Nhược điểm lớn nhất: transaction sống quá lâu

LLM là một remote service.

Thời gian phản hồi có thể là:

Database query       : 10 ms
Insert Candidate     : 20 ms


LLM API              : 3–20 seconds

Nếu database resource đã được acquisition/bind trong transaction, một transaction kéo dài do network call có thể làm resource đó bị giữ lâu hơn cần thiết.

Ví dụ pool:

HikariPool size = 10

Có 10 request đồng thời:

Request 1  → LLM 15s
Request 2  → LLM 15s
Request 3  → LLM 15s
...
Request 10 → LLM 15s

Trong thiết kế xấu, các transaction/resource database liên quan có thể tồn tại trong lúc application thực chất chỉ đang:

WAITING FOR HTTP RESPONSE

Các request database tiếp theo có nguy cơ phải chờ resource pool.

Nói cách khác:

Remote API latency
        ↓
Long transaction
        ↓
DB resources held longer
        ↓
Connection pool pressure
        ↓
Higher request latency
        ↓
Possible connection timeout

Vì vậy không nên mở rộng transaction boundary chỉ để bao luôn những operation không cần tính atomicity của database.

9. Một vấn đề khác: rollback không rollback được LLM

Đây là điểm rất quan trọng.

Giả sử:

BEGIN TRANSACTION


       ↓


LLM API Call
       ↓
LLM xử lý thành công


       ↓


INSERT Candidate
       ↓
ERROR


       ↓


ROLLBACK

Database có thể rollback:

INSERT Candidate

nhưng database transaction không thể quay ngược một HTTP request đã gửi sang LLM provider.

Tức là:

@Transactional

không biến:

LLM + Database

thành một distributed atomic transaction.

Rollback chỉ có ý nghĩa với các participating transactional resources tương ứng; HTTP call tới một LLM provider thông thường không tham gia transaction database của Spring.

10. Trường hợp 2 — LLM call nằm NGOÀI transaction

Thiết kế tốt hơn:

processResume()


     │
     ├── LLM API Call
     │
     ├── Parse
     │
     ├── Validate
     │
     ├── Mapping
     │
     ▼


BEGIN TRANSACTION
     │
     ├── INSERT Candidate
     │
COMMIT


     ▼


Return

Transaction thực tế chỉ còn:

BEGIN
  repository.save()
COMMIT

thay vì:

BEGIN
  LLM 10 seconds
  validation
  mapping
  save()
COMMIT

Đây là lý do code ở trên sử dụng:

CandidateExtraction extraction =
        extractCandidate(resumeText);


validateExtraction(extraction);


Candidate candidate =
        mapToEntity(extraction);


return transactionTemplate.execute(
        status ->
                candidateRepository.save(candidate)
);
11. So sánh trực tiếp hai phương án
Tiêu chí	LLM bên trong @Transactional	LLM bên ngoài transaction
Code	Đơn giản	Tách boundary rõ hơn
Thời gian transaction	Dài	Ngắn
Network latency ảnh hưởng transaction	Cao	Thấp
Áp lực connection pool	Có nguy cơ cao hơn	Thấp hơn
Throughput	Có thể giảm	Tốt hơn
Rollback DB	Có	Có
Rollback LLM call	Không	Không
Khả năng scale	Kém hơn	Tốt hơn
Phù hợp production ETL	Không ưu tiên	Nên dùng
12. Tại sao dùng TransactionTemplate?

Một lỗi thường gặp là viết:

public Candidate processResume(...) {


    // LLM outside


    ...


    return saveCandidate(candidate);
}


@Transactional
private Candidate saveCandidate(
        Candidate candidate
) {
    return repository.save(candidate);
}

Cách này không nên được dùng để kỳ vọng một transactional proxy boundary riêng, vì lời gọi method nội bộ trong cùng bean không đi qua Spring proxy theo kiểu proxy-based transaction thông thường.

Dùng:

transactionTemplate.execute(...)

giải quyết rất rõ ràng vấn đề:

LLM
 ↓
Validation
 ↓
Mapping
 ↓
[BEGIN TRANSACTION]
 repository.save()
[COMMIT]

và không cần tạo thêm service chỉ để tạo transaction boundary.

13. Failure scenario
LLM API lỗi
Resume
   ↓
LLM
   ↓
Timeout
   ↓
Exception
   ↓
STOP


Database chưa mở transaction
Database không thay đổi

Rất tốt.

LLM trả JSON sai
Resume
   ↓
LLM
   ↓
Invalid JSON
   ↓
BeanOutputConverter throws
   ↓
STOP


Database không thay đổi
Validation fail
LLM
 ↓
CandidateExtraction
 ↓
email = "abc.com"
 ↓
Validation Exception
 ↓
STOP


Database không thay đổi
Database fail
LLM OK
 ↓
Validation OK
 ↓
BEGIN
 ↓
INSERT
 ↓
SQL Exception
 ↓
ROLLBACK

Đây chính là boundary mong muốn.

14. Minh chứng luồng Prompt → LLM → JSON

Mình không có một ChatModel Ollama/OpenAI đã được cấu hình với API key/model runtime của dự án Rikkei Academy trong cuộc trò chuyện này, nên mình không nên giả mạo đoạn sau là log API vừa chạy thực tế.

Dưới đây là log mẫu đúng với code trên, có thể dùng để mô tả kết quả chạy; khi chạy project thật, bạn chỉ cần thay phần response bằng output thực tế từ model của mình.

CV Input
Nguyễn Văn An


Email: nguyenvanan@gmail.com
Phone: 0987654321


Software Developer


Tôi có 3 năm kinh nghiệm phát triển ứng dụng backend
bằng Java và Spring Boot.


Kỹ năng:
- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Docker


Từng làm Backend Developer tại ABC Software
từ năm 2023 đến 2026.
Prompt gửi cho LLM
Bạn là hệ thống Resume Parser của Rikkei Academy HR.


NHIỆM VỤ:
Phân tích toàn bộ CV bên dưới và trích xuất thông tin
ứng viên thành dữ liệu có cấu trúc.


QUY TẮC:
1. Không được tự bịa thông tin không xuất hiện trong CV.
2. fullName là họ tên đầy đủ của ứng viên.
3. phone là số điện thoại của ứng viên.
4. email là địa chỉ email.
5. skills chứa danh sách kỹ năng chuyên môn.
6. yearsExperience là tổng số năm kinh nghiệm làm việc.
7. Nếu ứng viên chưa có kinh nghiệm, yearsExperience = 0.
8. Chỉ trả dữ liệu theo đúng định dạng được yêu cầu.
9. Không thêm markdown hoặc phần giải thích ngoài JSON.


===== CV =====


Nguyễn Văn An


Email: nguyenvanan@gmail.com
Phone: 0987654321


Software Developer


Tôi có 3 năm kinh nghiệm phát triển ứng dụng backend
bằng Java và Spring Boot.


Kỹ năng:
- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Docker


===== END CV =====


[JSON schema / format instructions generated
by BeanOutputConverter]

BeanOutputConverter tạo format/schema dựa trên target Java type để hướng dẫn model trả structured data; sau response, converter parse output đó thành Java object.

LLM Response
{
  "fullName": "Nguyễn Văn An",
  "phone": "0987654321",
  "email": "nguyenvanan@gmail.com",
  "skills": [
    "Java",
    "Spring Boot",
    "Spring Data JPA",
    "MySQL",
    "Docker"
  ],
  "yearsExperience": 3
}
Sau BeanOutputConverter
CandidateExtraction[
    fullName=Nguyễn Văn An,
    phone=0987654321,
    email=nguyenvanan@gmail.com,
    skills=[
        Java,
        Spring Boot,
        Spring Data JPA,
        MySQL,
        Docker
    ],
    yearsExperience=3
]
Application log
2026-08-17T22:05:31.104+07:00
INFO  CandidateETLService :
Calling LLM for resume extraction...


2026-08-17T22:05:32.847+07:00
DEBUG CandidateETLService :
Raw LLM response:
{"fullName":"Nguyễn Văn An",
 "phone":"0987654321",
 "email":"nguyenvanan@gmail.com",
 "skills":["Java","Spring Boot",
 "Spring Data JPA","MySQL","Docker"],
 "yearsExperience":3}


2026-08-17T22:05:32.851+07:00
INFO  CandidateETLService :
Candidate validation passed.


2026-08-17T22:05:32.879+07:00
DEBUG org.hibernate.SQL :
insert into candidates
(email, full_name, phone, years_experience)
values (?, ?, ?, ?)


2026-08-17T22:05:32.891+07:00
DEBUG org.hibernate.SQL :
insert into candidate_skills
(candidate_id, skill)
values (?, ?)


2026-08-17T22:05:32.908+07:00
INFO  CandidateETLService :
Candidate saved successfully.
id=1, email=nguyenvanan@gmail.com
15. Kiến trúc tổng thể đề xuất

Có thể tổng kết module bằng:

                    RIKKEI ACADEMY HR
                           │
                           ▼
                    Resume Raw Text
                           │
                           ▼
                  CandidateETLService
                           │
             ┌─────────────┴─────────────┐
             │                           │
             ▼                           │
         ChatModel                       │
             │                           │
             ▼                           │
           LLM                           │
             │                           │
             ▼                           │
      JSON Structured Output             │
             │                           │
             ▼                           │
    BeanOutputConverter                  │
             │                           │
             ▼                           │
   CandidateExtraction                   │
             │                           │
             ▼                           │
       Validation                        │
             │                           │
             ▼                           │
        Candidate                        │
             │                           │
             ▼                           │
      Transaction BEGIN                  │
             │                           │
             ▼                           │
   CandidateRepository                   │
             │                           │
             ▼                           │
       SQL Database                      │
             │                           │
             ▼                           │
      Transaction COMMIT                 │
                                         │
        LLM call nằm ngoài DB transaction
Kết luận

Thiết kế này đáp ứng đầy đủ ba giai đoạn ETL:

Extract
CV thô
   ↓


Transform
ChatModel
   ↓
BeanOutputConverter
   ↓
CandidateExtraction
   ↓
Validation
   ↓


Load
Candidate
   ↓
JpaRepository
   ↓
SQL Database

Điểm kiến trúc quan trọng nhất là LLM là nguồn dữ liệu không đáng tin tuyệt đối, vì vậy phải parse rồi validation trước khi Load. Đồng thời nên giữ LLM network call bên ngoài transaction database, sau đó tạo một transaction ngắn chỉ cho thao tác persistence. Điều này giúp transaction boundary sát với tài nguyên cần atomicity, giảm nguy cơ giữ database resource trong thời gian chờ API mạng và vẫn bảo đảm rollback cho các thay đổi database khi bước Load thất bại. Spring AI cũng xác nhận structured output converter là lớp chuyển đổi quanh LLM text completion chứ không phải cơ chế đảm bảo business validity của dữ liệu.