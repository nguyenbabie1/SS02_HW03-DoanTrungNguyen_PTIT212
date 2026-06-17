### **1\. Giải thích nguyên lý sinh lỗi ảo giác (Hallucination)**

Hallucination xảy ra khi AI tạo ra thông tin nghe có vẻ hợp lý nhưng thực tế không chính xác hoặc không tồn tại. Trong trường hợp này, prompt yêu cầu sử dụng phương thức `StringUtils.hasSpecialCharacters()`, trong khi thư viện Apache Commons Lang không hề cung cấp phương thức đó.

Do AI hoạt động dựa trên việc dự đoán chuỗi từ tiếp theo từ dữ liệu đã học thay vì kiểm tra trực tiếp tài liệu API, nó có thể suy luận rằng:

* `StringUtils` là một lớp rất phổ biến.  
* Nhiều thư viện thường có các hàm tiện ích kiểm tra chuỗi.  
* Tên `hasSpecialCharacters()` nghe hợp lý và đúng ngữ cảnh.

Vì vậy AI dễ "tự bịa" ra phương thức này và sinh mã nguồn như thể nó tồn tại thật. Nếu lập trình viên tin tưởng hoàn toàn kết quả mà không kiểm tra tài liệu chính thức thì sẽ gặp lỗi biên dịch hoặc lỗi khi chạy chương trình.

Nguyên nhân chính là:

* Prompt chứa thông tin sai lệch ngay từ đầu.  
* AI không tự động xác minh sự tồn tại của API.  
* Người dùng không yêu cầu AI chứng minh nguồn gốc hoặc tài liệu của phương thức được sử dụng.

---

### **2\. Prompt tối ưu mới**

Hãy viết một chương trình Java kiểm tra xem một chuỗi đầu vào có chứa ký tự đặc biệt hay không.

Yêu cầu:

1. Chỉ sử dụng các API chính thức của Java Standard Library hoặc các thư viện phổ biến có tài liệu chính thức.  
2. Không được sử dụng bất kỳ phương thức nào nếu không chắc chắn rằng phương thức đó thực sự tồn tại.  
3. Trước khi viết mã nguồn, hãy giải thích ngắn gọn phương thức hoặc lớp được sử dụng và cho biết nó thuộc thư viện nào.  
4. Nếu sử dụng biểu thức chính quy (Regular Expression), hãy giải thích ý nghĩa của regex.  
5. Nêu rõ cơ sở tài liệu chính thống (Java Documentation hoặc tài liệu chính thức của thư viện) chứng minh API được sử dụng là có thật.  
6. Viết hàm Java tên là containsSpecialCharacter(String input) trả về true nếu chuỗi chứa ký tự đặc biệt và false nếu không.  
7. Kèm ví dụ sử dụng hàm trong phương thức main().

### **3\. Mã nguồn Java do AI sinh ra**

Giải pháp dưới đây sử dụng:

* Lớp `String`  
* Lớp `Pattern` trong package `java.util.regex`

Đây đều là các API chính thức của Java Standard Library.

Regex sử dụng:

\[^a-zA-Z0-9 \]

Ý nghĩa:

* `a-zA-Z`: chữ cái tiếng Anh.  
* `0-9`: chữ số.  
* dấu cách `" "`.  
* `^` bên trong `[]` nghĩa là phủ định.

Do đó regex này sẽ khớp với bất kỳ ký tự nào không phải chữ cái, số hoặc khoảng trắng.

import java.util.regex.Pattern;

public class SpecialCharacterChecker {

    private static final Pattern SPECIAL\_CHARACTER\_PATTERN \=

            Pattern.compile("\[^a-zA-Z0-9 \]");

    public static boolean containsSpecialCharacter(String input) {

        if (input \== null) {

            return false;

        }

        return SPECIAL\_CHARACTER\_PATTERN.matcher(input).find();

    }

    public static void main(String\[\] args) {

        String text1 \= "HelloWorld123";

        String text2 \= "Hello@World";

        String text3 \= "Java Programming";

        String text4 \= "ABC\#123";

        System.out.println(text1 \+ " \-\> "

                \+ containsSpecialCharacter(text1));

        System.out.println(text2 \+ " \-\> "

                \+ containsSpecialCharacter(text2));

        System.out.println(text3 \+ " \-\> "

                \+ containsSpecialCharacter(text3));

        System.out.println(text4 \+ " \-\> "

                \+ containsSpecialCharacter(text4));

    }

}

**Kết quả chạy:**

HelloWorld123 \-\> false

Hello@World \-\> true

Java Programming \-\> false

ABC\#123 \-\> true

Cách tiếp cận này tránh được hiện tượng hallucination vì chỉ sử dụng các API chuẩn của Java đã được tài liệu hóa chính thức và yêu cầu AI giải thích nguồn gốc của API trước khi sinh mã nguồn.

