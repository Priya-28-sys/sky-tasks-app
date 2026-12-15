import 'package:flutter/material.dart';

void main() => runApp(const SkyTasksApp());

const navy = Color(0xFF17345F);
const blue = Color(0xFF397CC8);
const sky = Color(0xFFB8DDFB);
const pale = Color(0xFFEAF5FF);
const white = Color(0xFFFFFFFF);

enum Priority { high, medium, low }

enum TaskFilter { all, pending, completed }

class Todo {
  String title;
  bool done;
  Priority priority;
  DateTime? dueDate;
  final Key key = UniqueKey();

  Todo(
    this.title, {
    this.done = false,
    this.priority = Priority.medium,
    this.dueDate,
  });
}

class SkyTasksApp extends StatelessWidget {
  const SkyTasksApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'SkyTasks',
      theme: ThemeData(
        useMaterial3: true,
        scaffoldBackgroundColor: sky,
        colorScheme: ColorScheme.fromSeed(seedColor: blue),
      ),
      home: const TodoPage(),
    );
  }
}

class TodoPage extends StatefulWidget {
  const TodoPage({super.key});

  @override
  State<TodoPage> createState() => _TodoPageState();
}

class _TodoPageState extends State<TodoPage> {
  final List<Todo> todos = [];
  final controller = TextEditingController();

  Priority selectedPriority = Priority.medium;
  TaskFilter filter = TaskFilter.all;

  int get completed => todos.where((t) => t.done).length;

  int get pending => todos.length - completed;

  double get progress => todos.isEmpty ? 0 : completed / todos.length;

  List<Todo> get visibleTodos {
    switch (filter) {
      case TaskFilter.pending:
        return todos.where((t) => !t.done).toList();
      case TaskFilter.completed:
        return todos.where((t) => t.done).toList();
      case TaskFilter.all:
        return todos;
    }
  }

  String get priorityName {
    switch (selectedPriority) {
      case Priority.high:
        return 'High';
      case Priority.medium:
        return 'Medium';
      case Priority.low:
        return 'Low';
    }
  }

  Color priorityColor(Priority p) {
    switch (p) {
      case Priority.high:
        return Colors.redAccent;
      case Priority.medium:
        return Colors.orange;
      case Priority.low:
        return Colors.green;
    }
  }

  void addTask() {
    final value = controller.text.trim();
    if (value.isEmpty) return;

    setState(() {
      todos.add(Todo(value, priority: selectedPriority));
      controller.clear();
      selectedPriority = Priority.medium;
    });

    FocusScope.of(context).unfocus();
  }

  void toggleTask(Todo todo, bool? value) {
    setState(() => todo.done = value ?? false);
  }

  void deleteTask(Todo todo) {
    final index = todos.indexOf(todo);

    setState(() => todos.remove(todo));

    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: const Text('Task deleted successfully'),
        backgroundColor: navy,
        behavior: SnackBarBehavior.floating,
        action: SnackBarAction(
          label: 'UNDO',
          textColor: Colors.white,
          onPressed: () {
            setState(() {
              todos.insert(index.clamp(0, todos.length), todo);
            });
          },
        ),
      ),
    );
  }

  void clearCompleted() {
    final removed = todos.where((t) => t.done).toList();
    if (removed.isEmpty) return;

    setState(() {
      todos.removeWhere((t) => t.done);
    });

    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text('${removed.length} tasks cleared'),
        backgroundColor: navy,
        behavior: SnackBarBehavior.floating,
        action: SnackBarAction(
          label: 'UNDO',
          textColor: Colors.white,
          onPressed: () {
            setState(() => todos.addAll(removed));
          },
        ),
      ),
    );
  }

  Future<DateTime?> chooseDate(DateTime? initial) async {
    final now = DateTime.now();
    return showDatePicker(
      context: context,
      initialDate: initial ?? now,
      firstDate: DateTime.now(),
      lastDate: DateTime(now.year + 10),
      builder: (context, child) {
        return Theme(
          data: Theme.of(context).copyWith(
            colorScheme: ColorScheme.fromSeed(seedColor: blue, primary: blue),
          ),
          child: child!,
        );
      },
    );
  }

  Future<void> editTask(Todo todo) async {
    final editController = TextEditingController(text: todo.title);
    Priority priority = todo.priority;
    DateTime? date = todo.dueDate;

    await showDialog(
      context: context,
      builder: (dialogContext) {
        return StatefulBuilder(
          builder: (context, refreshDialog) {
            return AlertDialog(
              backgroundColor: white,
              title: const Text('Edit Task', style: TextStyle(color: navy)),
              content: SingleChildScrollView(
                child: Column(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    TextField(
                      controller: editController,
                      autofocus: true,
                      decoration: const InputDecoration(
                        labelText: 'Task name',
                        border: OutlineInputBorder(),
                      ),
                    ),
                    const SizedBox(height: 18),
                    DropdownButtonFormField<Priority>(
                      value: priority,
                      decoration: const InputDecoration(
                        labelText: 'Priority',
                        border: OutlineInputBorder(),
                      ),
                      items: Priority.values.map((p) {
                        return DropdownMenuItem(
                          value: p,
                          child: Text(
                            p.name.toUpperCase(),
                            style: TextStyle(color: priorityColor(p)),
                          ),
                        );
                      }).toList(),
                      onChanged: (value) {
                        if (value != null) {
                          refreshDialog(() => priority = value);
                        }
                      },
                    ),
                    const SizedBox(height: 12),
                    OutlinedButton.icon(
                      onPressed: () async {
                        final picked = await chooseDate(date);
                        if (picked != null) {
                          refreshDialog(() => date = picked);
                        }
                      },
                      icon: const Icon(Icons.calendar_month),
                      label: Text(
                        date == null
                            ? 'Choose due date'
                            : '${date!.day}/${date!.month}/${date!.year}',
                      ),
                    ),
                    if (date != null)
                      TextButton(
                        onPressed: () {
                          refreshDialog(() => date = null);
                        },
                        child: const Text('Remove due date'),
                      ),
                  ],
                ),
              ),
              actions: [
                TextButton(
                  onPressed: () => Navigator.pop(dialogContext),
                  child: const Text('Cancel'),
                ),
                ElevatedButton(
                  onPressed: () {
                    final title = editController.text.trim();
                    if (title.isEmpty) return;

                    setState(() {
                      todo.title = title;
                      todo.priority = priority;
                      todo.dueDate = date;
                    });

                    Navigator.pop(dialogContext);
                  },
                  child: const Text('Save'),
                ),
              ],
            );
          },
        );
      },
    );

    editController.dispose();
  }

  String dateText(DateTime date) => '${date.day}/${date.month}/${date.year}';

  @override
  void dispose() {
    controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final items = visibleTodos;

    return Scaffold(
      body: Container(
        decoration: const BoxDecoration(
          gradient: LinearGradient(
            begin: Alignment.topCenter,
            end: Alignment.bottomCenter,
            colors: [Color(0xFF73B6F1), Color(0xFFB9DDF9), Color(0xFFEAF5FF)],
          ),
        ),
        child: Stack(
          children: [
            const Positioned(
              top: 35,
              left: -20,
              child: CloudDecoration(size: 100),
            ),
            const Positioned(
              top: 230,
              right: -25,
              child: CloudDecoration(size: 110),
            ),
            SafeArea(
              child: Column(
                children: [
                  // HEADER
                  Padding(
                    padding: const EdgeInsets.fromLTRB(22, 22, 22, 12),
                    child: Row(
                      children: [
                        const Expanded(
                          child: Column(
                            crossAxisAlignment: CrossAxisAlignment.start,
                            children: [
                              Text(
                                'YOUR DAILY SPACE',
                                style: TextStyle(
                                  color: navy,
                                  letterSpacing: 3,
                                  fontSize: 11,
                                  fontWeight: FontWeight.bold,
                                ),
                              ),
                              SizedBox(height: 8),
                              Text(
                                'SkyTasks ☁️',
                                style: TextStyle(
                                  color: navy,
                                  fontSize: 30,
                                  fontWeight: FontWeight.bold,
                                ),
                              ),
                              SizedBox(height: 5),
                              Text(
                                'Dream big, stay organized!',
                                style: TextStyle(
                                  color: navy,
                                  fontStyle: FontStyle.italic,
                                ),
                              ),
                            ],
                          ),
                        ),
                        const CircleAvatar(
                          radius: 27,
                          backgroundColor: white,
                          child: Icon(
                            Icons.wb_sunny_rounded,
                            color: Color(0xFFFFB547),
                            size: 30,
                          ),
                        ),
                      ],
                    ),
                  ),

                  // STATISTICS
                  Padding(
                    padding: const EdgeInsets.symmetric(
                      horizontal: 16,
                      vertical: 8,
                    ),
                    child: Row(
                      children: [
                        statCard(
                          'All Tasks',
                          todos.length.toString(),
                          Icons.list_alt,
                        ),
                        statCard('Pending', pending.toString(), Icons.schedule),
                        statCard(
                          'Completed',
                          completed.toString(),
                          Icons.check_circle_outline,
                        ),
                      ],
                    ),
                  ),

                  // PROGRESS
                  Container(
                    margin: const EdgeInsets.symmetric(
                      horizontal: 20,
                      vertical: 8,
                    ),
                    padding: const EdgeInsets.all(18),
                    decoration: BoxDecoration(
                      color: white.withOpacity(0.96),
                      borderRadius: BorderRadius.circular(22),
                    ),
                    child: Column(
                      children: [
                        Row(
                          mainAxisAlignment: MainAxisAlignment.spaceBetween,
                          children: [
                            const Text(
                              "Today's Progress",
                              style: TextStyle(
                                color: navy,
                                fontWeight: FontWeight.bold,
                                fontSize: 16,
                              ),
                            ),
                            Text(
                              '${(progress * 100).round()}%',
                              style: const TextStyle(
                                color: blue,
                                fontWeight: FontWeight.bold,
                                fontSize: 17,
                              ),
                            ),
                          ],
                        ),
                        const SizedBox(height: 13),
                        ClipRRect(
                          borderRadius: BorderRadius.circular(20),
                          child: LinearProgressIndicator(
                            value: progress,
                            minHeight: 10,
                            backgroundColor: pale,
                            valueColor: const AlwaysStoppedAnimation(blue),
                          ),
                        ),
                        const SizedBox(height: 9),
                        Text(
                          pending == 0 && todos.isNotEmpty
                              ? 'Amazing! All tasks completed! 🎉'
                              : '$pending tasks left. Keep going!',
                          style: const TextStyle(color: navy, fontSize: 12),
                        ),
                      ],
                    ),
                  ),

                  // FILTERS
                  Padding(
                    padding: const EdgeInsets.fromLTRB(20, 8, 20, 5),
                    child: Row(
                      children: [
                        const Expanded(
                          child: Text(
                            'MY TASKS',
                            style: TextStyle(
                              color: navy,
                              fontSize: 14,
                              fontWeight: FontWeight.bold,
                              letterSpacing: 2,
                            ),
                          ),
                        ),
                        if (completed > 0)
                          TextButton.icon(
                            onPressed: clearCompleted,
                            icon: const Icon(
                              Icons.delete_sweep_outlined,
                              size: 18,
                            ),
                            label: const Text('Clear done'),
                            style: TextButton.styleFrom(foregroundColor: navy),
                          ),
                      ],
                    ),
                  ),

                  Padding(
                    padding: const EdgeInsets.symmetric(
                      horizontal: 20,
                      vertical: 5,
                    ),
                    child: SegmentedButton<TaskFilter>(
                      segments: const [
                        ButtonSegment(
                          value: TaskFilter.all,
                          label: Text('All'),
                          icon: Icon(Icons.list),
                        ),
                        ButtonSegment(
                          value: TaskFilter.pending,
                          label: Text('Pending'),
                          icon: Icon(Icons.schedule),
                        ),
                        ButtonSegment(
                          value: TaskFilter.completed,
                          label: Text('Done'),
                          icon: Icon(Icons.check),
                        ),
                      ],
                      selected: {filter},
                      onSelectionChanged: (value) {
                        setState(() => filter = value.first);
                      },
                      style: SegmentedButton.styleFrom(
                        backgroundColor: white,
                        selectedBackgroundColor: blue,
                        selectedForegroundColor: white,
                      ),
                    ),
                  ),

                  // TASK LIST
                  Expanded(
                    child: items.isEmpty
                        ? Center(
                            child: Column(
                              mainAxisAlignment: MainAxisAlignment.center,
                              children: [
                                const Icon(
                                  Icons.cloud_outlined,
                                  size: 65,
                                  color: white,
                                ),
                                const SizedBox(height: 12),
                                Text(
                                  filter == TaskFilter.all
                                      ? 'Your sky is clear!'
                                      : filter == TaskFilter.pending
                                      ? 'No pending tasks!'
                                      : 'No completed tasks yet!',
                                  style: const TextStyle(
                                    color: navy,
                                    fontSize: 18,
                                    fontWeight: FontWeight.bold,
                                  ),
                                ),
                                const SizedBox(height: 6),
                                const Text(
                                  'Every small step matters.',
                                  style: TextStyle(color: navy),
                                ),
                              ],
                            ),
                          )
                        : ListView.builder(
                            padding: const EdgeInsets.fromLTRB(18, 8, 18, 10),
                            itemCount: items.length,
                            itemBuilder: (context, index) {
                              final todo = items[index];

                              return Dismissible(
                                key: todo.key,
                                direction: DismissDirection.endToStart,
                                onDismissed: (_) => deleteTask(todo),
                                background: Container(
                                  margin: const EdgeInsets.only(bottom: 12),
                                  alignment: Alignment.centerRight,
                                  padding: const EdgeInsets.only(right: 25),
                                  decoration: BoxDecoration(
                                    color: Colors.redAccent,
                                    borderRadius: BorderRadius.circular(18),
                                  ),
                                  child: const Icon(
                                    Icons.delete,
                                    color: white,
                                    size: 28,
                                  ),
                                ),
                                child: Container(
                                  margin: const EdgeInsets.only(bottom: 12),
                                  decoration: BoxDecoration(
                                    color: white,
                                    borderRadius: BorderRadius.circular(18),
                                    boxShadow: [
                                      BoxShadow(
                                        color: navy.withOpacity(0.06),
                                        blurRadius: 7,
                                        offset: const Offset(0, 3),
                                      ),
                                    ],
                                  ),
                                  child: Padding(
                                    padding: const EdgeInsets.symmetric(
                                      vertical: 7,
                                      horizontal: 5,
                                    ),
                                    child: Row(
                                      children: [
                                        Checkbox(
                                          value: todo.done,
                                          activeColor: blue,
                                          onChanged: (v) => toggleTask(todo, v),
                                        ),
                                        Expanded(
                                          child: InkWell(
                                            onTap: () => editTask(todo),
                                            child: Column(
                                              crossAxisAlignment:
                                                  CrossAxisAlignment.start,
                                              children: [
                                                Text(
                                                  todo.title,
                                                  style: TextStyle(
                                                    color: navy,
                                                    fontWeight: FontWeight.w600,
                                                    decoration: todo.done
                                                        ? TextDecoration
                                                              .lineThrough
                                                        : null,
                                                  ),
                                                ),
                                                const SizedBox(height: 5),
                                                Wrap(
                                                  spacing: 9,
                                                  runSpacing: 3,
                                                  children: [
                                                    Text(
                                                      todo.priority.name
                                                          .toUpperCase(),
                                                      style: TextStyle(
                                                        color: priorityColor(
                                                          todo.priority,
                                                        ),
                                                        fontSize: 10,
                                                        fontWeight:
                                                            FontWeight.bold,
                                                      ),
                                                    ),
                                                    if (todo.dueDate != null)
                                                      Text(
                                                        'Due: ${dateText(todo.dueDate!)}',
                                                        style: const TextStyle(
                                                          color: navy,
                                                          fontSize: 10,
                                                        ),
                                                      ),
                                                  ],
                                                ),
                                              ],
                                            ),
                                          ),
                                        ),
                                        IconButton(
                                          tooltip: 'Edit task',
                                          onPressed: () => editTask(todo),
                                          icon: const Icon(
                                            Icons.edit_outlined,
                                            color: blue,
                                            size: 20,
                                          ),
                                        ),
                                        IconButton(
                                          tooltip: 'Delete task',
                                          onPressed: () => deleteTask(todo),
                                          icon: const Icon(
                                            Icons.delete_outline,
                                            color: Colors.redAccent,
                                            size: 21,
                                          ),
                                        ),
                                      ],
                                    ),
                                  ),
                                ),
                              );
                            },
                          ),
                  ),

                  // ADD TASK
                  Container(
                    padding: const EdgeInsets.fromLTRB(18, 13, 18, 15),
                    decoration: const BoxDecoration(
                      color: white,
                      borderRadius: BorderRadius.vertical(
                        top: Radius.circular(25),
                      ),
                    ),
                    child: Column(
                      children: [
                        Row(
                          children: [
                            Expanded(
                              child: TextField(
                                controller: controller,
                                onSubmitted: (_) => addTask(),
                                decoration: InputDecoration(
                                  hintText: 'Write a new task...',
                                  filled: true,
                                  fillColor: pale,
                                  border: OutlineInputBorder(
                                    borderRadius: BorderRadius.circular(15),
                                    borderSide: BorderSide.none,
                                  ),
                                  contentPadding: const EdgeInsets.symmetric(
                                    horizontal: 15,
                                    vertical: 15,
                                  ),
                                ),
                              ),
                            ),
                            const SizedBox(width: 9),
                            SizedBox(
                              height: 52,
                              width: 52,
                              child: ElevatedButton(
                                onPressed: addTask,
                                style: ElevatedButton.styleFrom(
                                  backgroundColor: blue,
                                  foregroundColor: white,
                                  padding: EdgeInsets.zero,
                                  shape: RoundedRectangleBorder(
                                    borderRadius: BorderRadius.circular(15),
                                  ),
                                ),
                                child: const Icon(Icons.add, size: 28),
                              ),
                            ),
                          ],
                        ),
                        const SizedBox(height: 10),
                        Row(
                          children: [
                            const Text(
                              'Priority:',
                              style: TextStyle(
                                color: navy,
                                fontWeight: FontWeight.w600,
                              ),
                            ),
                            const SizedBox(width: 10),
                            DropdownButton<Priority>(
                              value: selectedPriority,
                              underline: const SizedBox(),
                              items: Priority.values.map((p) {
                                return DropdownMenuItem(
                                  value: p,
                                  child: Text(
                                    p.name.toUpperCase(),
                                    style: TextStyle(
                                      color: priorityColor(p),
                                      fontSize: 12,
                                      fontWeight: FontWeight.bold,
                                    ),
                                  ),
                                );
                              }).toList(),
                              onChanged: (value) {
                                if (value != null) {
                                  setState(() {
                                    selectedPriority = value;
                                  });
                                }
                              },
                            ),
                          ],
                        ),
                        const Text(
                          "You've got this! ♡",
                          style: TextStyle(
                            color: navy,
                            fontStyle: FontStyle.italic,
                            fontWeight: FontWeight.w600,
                          ),
                        ),
                      ],
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget statCard(String title, String value, IconData icon) {
    return Expanded(
      child: Container(
        margin: const EdgeInsets.symmetric(horizontal: 4),
        padding: const EdgeInsets.symmetric(vertical: 13, horizontal: 5),
        decoration: BoxDecoration(
          color: white.withOpacity(0.95),
          borderRadius: BorderRadius.circular(17),
        ),
        child: Column(
          children: [
            Icon(icon, color: blue, size: 22),
            const SizedBox(height: 6),
            Text(
              value,
              style: const TextStyle(
                color: navy,
                fontSize: 21,
                fontWeight: FontWeight.bold,
              ),
            ),
            Text(
              title,
              textAlign: TextAlign.center,
              style: const TextStyle(color: navy, fontSize: 10),
            ),
          ],
        ),
      ),
    );
  }
}

class CloudDecoration extends StatelessWidget {
  final double size;

  const CloudDecoration({super.key, required this.size});

  @override
  Widget build(BuildContext context) {
    return IgnorePointer(
      child: Icon(Icons.cloud, size: size, color: white.withOpacity(0.30)),
    );
  }
}
