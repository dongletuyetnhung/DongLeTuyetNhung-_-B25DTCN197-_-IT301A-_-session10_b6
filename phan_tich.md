Phân tích DescriptionEditor
Chạy tay kịch bản với mã hiện tại
write("Tai nghe"): parts = ["Tai nghe"], undo_stack = ["Tai nghe"], redo_stack = []

write("không dây"): parts = ["Tai nghe", "không dây"], undo_stack = ["Tai nghe", "không dây"], redo_stack = []

write("chống ồn"): parts = ["Tai nghe", "không dây", "chống ồn"], undo_stack = ["Tai nghe", "không dây", "chống ồn"], redo_stack = []

undo(): parts = ["Tai nghe", "không dây"], undo_stack = ["Tai nghe", "không dây"], redo_stack = ["chống ồn"] -> In: Hoàn tác: Tai nghe không dây

redo() (lỗi: không đẩy lại vào undo_stack): parts = ["Tai nghe", "không dây", "chống ồn"], undo_stack = ["Tai nghe", "không dây"], redo_stack = []

undo() (lần 2): pop "không dây" từ undo_stack, pop "chống ồn" từ parts, push "không dây" vào redo_stack -> parts = ["Tai nghe", "không dây"], undo_stack = ["Tai nghe"], redo_stack = ["không dây"] -> In: Làm lại rồi hoàn tác: Tai nghe không dây

write("pin 30 giờ") (lỗi: không xóa redo_stack): parts = ["Tai nghe", "không dây", "pin 30 giờ"], undo_stack = ["Tai nghe", "không dây", "pin 30 giờ"], redo_stack = ["không dây"]

redo() (lần 2): pop "không dây" từ redo_stack, append vào parts -> parts = ["Tai nghe", "không dây", "pin 30 giờ", "không dây"] -> In: Viết mới rồi làm lại: Tai nghe không dây pin 30 giờ không dây

Vòng lặp for _ in range(5): ed.undo():

Lần 1: pop "pin 30 giờ" -> undo_stack = ["Tai nghe", "không dây"], redo_stack = ["không dây", "pin 30 giờ"]

Lần 2: pop "không dây" -> undo_stack = ["Tai nghe"], redo_stack = ["không dây", "pin 30 giờ", "không dây"]

Lần 3: pop "Tai nghe" -> undo_stack = [], redo_stack = ["không dây", "pin 30 giờ", "không dây", "Tai nghe"]

Lần 4: gọi self.undo_stack.pop() khi rỗng -> IndexError: pop from empty list.

Vì sao undo_stack rỗng dù mô tả vẫn còn cụm từ?
Vì redo() đưa cụm "chống ồn" trở lại parts nhưng quên đẩy lại vào undo_stack, làm lệch số lượng giữa parts và undo_stack nên undo_stack cạn trước khi parts hết phần tử.