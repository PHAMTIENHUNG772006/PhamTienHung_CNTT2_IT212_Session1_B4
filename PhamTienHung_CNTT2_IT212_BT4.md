Theo em là chọn prompt 2 : 

Prompt 2: "Hãy chuyển đổi hàm Java duyệt mảng bằng vòng lặp for dưới đây sang sử dụng Java Stream API để code ngắn gọn và dễ bảo trì hơn. Giải thích lý do tối ưu."
 Hãy chọn prompt nào sẽ mang lại kết quả tối ưu và chính xác nhất theo kiến thức đã học ở Lesson 2. Giải thích ngắn gọn lý do tại sao prompt còn lại chưa tốt.


Lý do chọn prompt 2 : 

Prompt 2

"Hãy chuyển đổi hàm Java duyệt mảng bằng vòng lặp for dưới đây sang sử dụng Java Stream API để code ngắn gọn và dễ bảo trì hơn. Giải thích lý do tối ưu."

Tốt hơn vì:

Prompt đã xác định rõ:

Đối tượng cần xử lý: hàm Java dùng vòng lặp for.
Kỹ thuật mong muốn: Java Stream API.
Mục tiêu: code ngắn gọn và dễ bảo trì.
Yêu cầu đầu ra: giải thích lý do tối ưu.

AI sẽ hiểu chính xác cần thực hiện:

public static boolean hasLargeNumber(List<Integer> numbers) {
    return numbers.stream()
                  .anyMatch(number -> number > 100);
}

và giải thích lợi ích của Stream API.

Kết luận

Chọn Prompt 2 vì prompt này có:

Mục tiêu rõ ràng.
Ràng buộc cụ thể.
Chỉ rõ công nghệ cần sử dụng (Java Stream API).
Mô tả kết quả mong muốn (code ngắn gọn, dễ bảo trì và có giải thích).

Prompt 1 chưa tốt vì quá mơ hồ, không nêu rõ hướng tối ưu và không cung cấp đủ ngữ cảnh, khiến AI có thể đưa ra kết quả không đúng với nhu cầu thực tế.

Theo Lesson 2 về Prompt Engineering, Prompt 2 đáp ứng nguyên tắc "Specific & Clear Prompt" (Prompt cụ thể và rõ ràng), nên sẽ cho kết quả chính xác và phù hợp hơn Prompt 1.