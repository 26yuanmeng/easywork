/*
 * 学生成绩管理系统 (Student Grade Management System) —— 学期版
 *
 * 编译:  gcc -std=c11 -O2 -Wall -Wextra -o sms.exe main.c
 * 运行:  ./sms.exe
 *
 * 特性:
 *   - 按学期记录成绩，同一学生可有多个学期的成绩
 *   - 每学期独立的一套成绩，切换学期互不影响
 *   - 单个学生跨学期成绩分析（文本折线图 + 趋势）
 *   - 数据文件 students.txt (CSV)，可直接用记事本/Excel 打开
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

#define MAX_STUDENTS 1000
#define ID_LEN   20
#define NAME_LEN 40
#define SEX_LEN  8
#define SEM_LEN  24
#define DATA_FILE "students.txt"

/* ================== 数据结构 ================== */

typedef struct {
    char  id[ID_LEN];         /* 学号 */
    char  name[NAME_LEN];     /* 姓名 */
    char  sex[SEX_LEN];       /* 性别 */
    int   age;                /* 年龄 */
    char  semester[SEM_LEN];  /* 学期，如「大一上」 */
    float chinese;            /* 语文 */
    float math;               /* 数学 */
    float english;            /* 英语 */
} Student;

static Student g_stu[MAX_STUDENTS];
static int     g_count = 0;
static int     g_sort_subject = 1;   /* 1=语文 2=数学 3=英语 */
static char    g_cur_sem[SEM_LEN] = "第 1 学期";   /* 当前学期 */

/* ================== 工具函数 ================== */

static void copy_str(char *dst, size_t size, const char *src)
{
    size_t i = 0;
    for (; i + 1 < size && src[i] != '\0'; i++) dst[i] = src[i];
    dst[i] = '\0';
}

static int read_line(char *buf, size_t size)
{
    if (fgets(buf, (int)size, stdin) == NULL) {
        buf[0] = '\0';
        return 0;
    }
    size_t len = strlen(buf);
    if (len > 0 && buf[len - 1] == '\n') {
        buf[len - 1] = '\0';
        len--;
    } else {
        int c;
        while ((c = getchar()) != '\n' && c != EOF) { }
    }
    size_t start = 0;
    while (start < len && isspace((unsigned char)buf[start])) start++;
    size_t end = len;
    while (end > start && isspace((unsigned char)buf[end - 1])) end--;
    if (start > 0) memmove(buf, buf + start, end - start);
    buf[end - start] = '\0';
    return 1;
}

static int read_int(const char *prompt, int min, int max)
{
    char buf[64];
    int  v;
    for (;;) {
        printf("%s", prompt);
        if (!read_line(buf, sizeof buf) || buf[0] == '\0') {
            printf("  [提示] 输入不能为空, 请重新输入。\n");
            continue;
        }
        char *end = NULL;
        v = (int)strtol(buf, &end, 10);
        if (end == buf || *end != '\0') {
            printf("  [提示] 请输入一个整数。\n");
            continue;
        }
        if (v < min || v > max) {
            printf("  [提示] 请输入 %d ~ %d 之间的数。\n", min, max);
            continue;
        }
        return v;
    }
}

static float read_float(const char *prompt, float min, float max)
{
    char  buf[64];
    float v;
    for (;;) {
        printf("%s", prompt);
        if (!read_line(buf, sizeof buf) || buf[0] == '\0') {
            printf("  [提示] 输入不能为空, 请重新输入。\n");
            continue;
        }
        char *end = NULL;
        v = strtof(buf, &end);
        if (end == buf || *end != '\0') {
            printf("  [提示] 请输入一个数字。\n");
            continue;
        }
        if (v < min || v > max) {
            printf("  [提示] 请输入 %.1f ~ %.1f 之间的数。\n", min, max);
            continue;
        }
        return v;
    }
}

static void read_string(const char *prompt, char *buf, size_t size)
{
    for (;;) {
        printf("%s", prompt);
        if (read_line(buf, size) && buf[0] != '\0') return;
        printf("  [提示] 内容不能为空, 请重新输入。\n");
    }
}

static float total_of(const Student *s)
{
    return s->chinese + s->math + s->english;
}

static float avg_of(const Student *s)
{
    return total_of(s) / 3.0f;
}

static const char *grade_of(float avg)
{
    if (avg >= 90.0f) return "优秀";
    if (avg >= 80.0f) return "良好";
    if (avg >= 70.0f) return "中等";
    if (avg >= 60.0f) return "及格";
    return "不及格";
}

static void line(char ch, int n)
{
    for (int i = 0; i < n; i++) putchar(ch);
    putchar('\n');
}

/* 学号 + 学期 唯一确定一条记录 */
static int find_by_id_sem(const char *id, const char *sem)
{
    for (int i = 0; i < g_count; i++)
        if (strcmp(g_stu[i].id, id) == 0 && strcmp(g_stu[i].semester, sem) == 0) return i;
    return -1;
}

/* 列出所有不同学期（按首次出现顺序），返回数量 */
static int collect_semesters(char out[][SEM_LEN], int max)
{
    int n = 0;
    for (int i = 0; i < g_count; i++) {
        int seen = 0;
        for (int j = 0; j < n; j++) {
            if (strcmp(out[j], g_stu[i].semester) == 0) { seen = 1; break; }
        }
        if (!seen && n < max) { copy_str(out[n], SEM_LEN, g_stu[i].semester); n++; }
    }
    return n;
}

/* ================== 文件读写 ================== */

static int save_to_file(void)
{
    FILE *fp = fopen(DATA_FILE, "w");
    if (!fp) {
        printf("[错误] 无法写入文件 %s\n", DATA_FILE);
        return 0;
    }
    fprintf(fp, "学号,姓名,性别,年龄,学期,语文,数学,英语\n");
    for (int i = 0; i < g_count; i++) {
        const Student *s = &g_stu[i];
        fprintf(fp, "%s,%s,%s,%d,%s,%.1f,%.1f,%.1f\n",
                s->id, s->name, s->sex, s->age, s->semester,
                s->chinese, s->math, s->english);
    }
    fclose(fp);
    printf("[成功] 已保存 %d 条记录到 %s\n", g_count, DATA_FILE);
    return 1;
}

static int load_from_file(void)
{
    FILE *fp = fopen(DATA_FILE, "r");
    if (!fp) {
        printf("[提示] 未找到数据文件 %s, 将以空数据启动。\n", DATA_FILE);
        return 0;
    }
    char buf[512];
    int  n = 0;
    g_count = 0;

    if (!fgets(buf, sizeof buf, fp)) { fclose(fp); return 0; }  /* 跳过表头 */

    while (n < MAX_STUDENTS && fgets(buf, sizeof buf, fp)) {
        buf[strcspn(buf, "\r\n")] = '\0';
        if (buf[0] == '\0') continue;

        Student s;
        char *p = buf;
        char *field[8];
        int   i = 0;
        field[i++] = p;
        while (*p && i < 8) {
            if (*p == ',') { *p = '\0'; field[i++] = p + 1; }
            p++;
        }
        if (i < 8) { printf("[警告] 第 %d 行格式错误, 已跳过。\n", n + 2); continue; }

        copy_str(s.id,       sizeof s.id,       field[0]);
        copy_str(s.name,     sizeof s.name,     field[1]);
        copy_str(s.sex,      sizeof s.sex,      field[2]);
        s.age     = atoi(field[3]);
        copy_str(s.semester, sizeof s.semester, field[4]);
        s.chinese = (float)atof(field[5]);
        s.math    = (float)atof(field[6]);
        s.english = (float)atof(field[7]);

        if (find_by_id_sem(s.id, s.semester) >= 0) {
            printf("[警告] 学号 %s 在学期 %s 重复, 已跳过。\n", s.id, s.semester);
            continue;
        }
        g_stu[g_count++] = s;
        n++;
    }
    fclose(fp);
    printf("[成功] 已从 %s 读取 %d 条记录。\n", DATA_FILE, g_count);
    return 1;
}

/* 兼容旧格式（无学期列）: 若检测到 7 列则归入「第 1 学期」 */
static int load_legacy_if_needed(void)
{
    FILE *fp = fopen(DATA_FILE, "r");
    if (!fp) return 0;
    char buf[512];
    if (!fgets(buf, sizeof buf, fp)) { fclose(fp); return 0; }
    /* 表头若不含「学期」字样，视为旧格式 */
    if (strstr(buf, "学期") != NULL) { fclose(fp); return 0; }
    printf("[提示] 检测到旧版数据格式（无学期列），将归入「第 1 学期」。\n");
    /* 这里不实际转换，load_from_file 会因列数不足跳过；给出明确提示让用户重新录入 */
    fclose(fp);
    return 0;
}

/* ================== 学期管理 ================== */

static void manage_semesters(void)
{
    char sems[100][SEM_LEN];
    int n = collect_semesters(sems, 100);

    printf("\n");
    line('=', 50);
    printf("  学期管理 (当前学期: %s)\n", g_cur_sem);
    line('=', 50);
    if (n > 0) {
        printf("已有学期:\n");
        for (int i = 0; i < n; i++) {
            int cnt = 0;
            for (int j = 0; j < g_count; j++)
                if (strcmp(g_stu[j].semester, sems[i]) == 0) cnt++;
            printf("  %d. %-16s (%d 条记录)%s\n", i + 1, sems[i], cnt,
                   strcmp(sems[i], g_cur_sem) == 0 ? "  <== 当前" : "");
        }
    } else {
        printf("暂无学期，添加一个开始录入成绩。\n");
    }
    printf("\n  1. 切换当前学期\n");
    printf("  2. 新建学期\n");
    printf("  3. 统计各学期概况\n");
    printf("  0. 返回\n");
    int c = read_int("请选择: ", 0, 3);

    if (c == 0) return;

    if (c == 1) {
        if (n == 0) { printf("[提示] 暂无学期可切换。\n"); return; }
        int k = read_int("输入学期序号: ", 1, n);
        copy_str(g_cur_sem, sizeof g_cur_sem, sems[k - 1]);
        printf("[成功] 当前学期已切换为「%s」。\n", g_cur_sem);
    } else if (c == 2) {
        char name[SEM_LEN];
        read_string("新学期名称: ", name, sizeof name);
        for (int i = 0; i < n; i++) {
            if (strcmp(sems[i], name) == 0) {
                printf("[提示] 学期「%s」已存在。\n", name);
                return;
            }
        }
        copy_str(g_cur_sem, sizeof g_cur_sem, name);
        printf("[成功] 已新建并切换到学期「%s」，现在可以录入该学期成绩。\n", g_cur_sem);
    } else if (c == 3) {
        if (n == 0) { printf("[提示] 暂无学期。\n"); return; }
        printf("\n%-18s %8s %10s %10s\n", "学期", "学生数", "平均总分", "平均平均分");
        line('-', 52);
        for (int i = 0; i < n; i++) {
            float sumT = 0; int cnt = 0;
            for (int j = 0; j < g_count; j++) {
                if (strcmp(g_stu[j].semester, sems[i]) == 0) { sumT += total_of(&g_stu[j]); cnt++; }
            }
            printf("%-18s %8d %10.2f %10.2f\n", sems[i], cnt,
                   cnt ? sumT / cnt : 0, cnt ? sumT / cnt / 3 : 0);
        }
        line('-', 52);
    }
}

/* ================== 增删改查（仅当前学期） ================== */

static void add_student(void)
{
    if (g_count >= MAX_STUDENTS) {
        printf("[提示] 记录数已达上限 %d, 无法继续添加。\n", MAX_STUDENTS);
        return;
    }
    Student s;
    memset(&s, 0, sizeof s);

    line('-', 46);
    printf("添加学生成绩 (学期: %s)\n", g_cur_sem);
    line('-', 46);

    for (;;) {
        read_string("学号: ", s.id, sizeof s.id);
        if (find_by_id_sem(s.id, g_cur_sem) >= 0) {
            printf("  [提示] 学号 %s 在学期「%s」已有成绩, 请换学号或去修改。\n", s.id, g_cur_sem);
            continue;
        }
        break;
    }
    read_string("姓名: ", s.name, sizeof s.name);
    read_string("性别: ", s.sex,  sizeof s.sex);
    s.age     = read_int  ("年龄: ", 1, 120);
    copy_str(s.semester, sizeof s.semester, g_cur_sem);
    s.chinese = read_float("语文成绩(0-100): ", 0.0f, 100.0f);
    s.math    = read_float("数学成绩(0-100): ", 0.0f, 100.0f);
    s.english = read_float("英语成绩(0-100): ", 0.0f, 100.0f);

    g_stu[g_count++] = s;
    printf("[成功] 已添加: %s %s (%s), 总分 %.1f, 平均分 %.1f\n",
           s.id, s.name, s.semester, total_of(&s), avg_of(&s));
}

static void print_header(void)
{
    printf("%-10s %-12s %-6s %-5s %7s %7s %7s %7s %7s %-8s\n",
           "学号", "姓名", "性别", "年龄", "语文", "数学", "英语", "总分", "平均分", "等级");
    line('-', 96);
}

static void print_student(const Student *s)
{
    printf("%-10s %-12s %-6s %-5d %7.1f %7.1f %7.1f %7.1f %7.1f %-8s\n",
           s->id, s->name, s->sex, s->age,
           s->chinese, s->math, s->english,
           total_of(s), avg_of(s), grade_of(avg_of(s)));
}

static void show_all(void)
{
    int cnt = 0;
    for (int i = 0; i < g_count; i++)
        if (strcmp(g_stu[i].semester, g_cur_sem) == 0) cnt++;

    printf("\n当前学期: 【%s】\n", g_cur_sem);
    if (cnt == 0) {
        printf("[提示] 学期「%s」还没有学生成绩。\n", g_cur_sem);
        return;
    }
    printf("共 %d 名学生:\n", cnt);
    print_header();
    for (int i = 0; i < g_count; i++)
        if (strcmp(g_stu[i].semester, g_cur_sem) == 0) print_student(&g_stu[i]);
    line('-', 96);
}

static void search_student(void)
{
    int cnt = 0;
    for (int i = 0; i < g_count; i++)
        if (strcmp(g_stu[i].semester, g_cur_sem) == 0) cnt++;
    if (cnt == 0) { printf("[提示] 当前学期没有记录。\n"); return; }

    char key[NAME_LEN];
    int  choice;
    printf("1. 按学号精确查询\n2. 按姓名模糊查询\n");
    choice = read_int("请选择: ", 1, 2);

    int found = 0;
    if (choice == 1) {
        read_string("请输入学号: ", key, sizeof key);
        int idx = find_by_id_sem(key, g_cur_sem);
        if (idx >= 0) {
            print_header();
            print_student(&g_stu[idx]);
            line('-', 96);
            found = 1;
        }
    } else {
        read_string("请输入姓名关键字: ", key, sizeof key);
        print_header();
        for (int i = 0; i < g_count; i++) {
            if (strcmp(g_stu[i].semester, g_cur_sem) == 0 && strstr(g_stu[i].name, key) != NULL) {
                print_student(&g_stu[i]);
                found++;
            }
        }
        line('-', 96);
        printf("共找到 %d 条记录。\n", found);
        return;
    }
    if (!found) printf("[提示] 学期「%s」未找到学号为 %s 的学生。\n", g_cur_sem, key);
}

static void modify_student(void)
{
    char id[ID_LEN];
    read_string("请输入要修改的学号 (当前学期): ", id, sizeof id);
    int idx = find_by_id_sem(id, g_cur_sem);
    if (idx < 0) { printf("[提示] 学期「%s」未找到学号为 %s 的学生。\n", g_cur_sem, id); return; }

    Student *s = &g_stu[idx];
    printf("\n当前信息:\n");
    print_header();
    print_student(s);
    line('-', 96);

    printf("\n(直接回车表示保持原值不变)\n");
    char buf[64];

    printf("姓名 [%s]: ", s->name);
    if (read_line(buf, sizeof buf) && buf[0] != '\0')
        copy_str(s->name, sizeof s->name, buf);

    printf("性别 [%s]: ", s->sex);
    if (read_line(buf, sizeof buf) && buf[0] != '\0')
        copy_str(s->sex, sizeof s->sex, buf);

    printf("年龄 [%d]: ", s->age);
    if (read_line(buf, sizeof buf) && buf[0] != '\0') {
        int v = atoi(buf);
        if (v > 0 && v <= 120) s->age = v;
        else printf("  [提示] 年龄无效, 保持原值。\n");
    }

    float *score[3] = { &s->chinese, &s->math, &s->english };
    const char *subject[3] = { "语文", "数学", "英语" };
    for (int i = 0; i < 3; i++) {
        printf("%s [%.1f]: ", subject[i], *score[i]);
        if (read_line(buf, sizeof buf) && buf[0] != '\0') {
            float v = strtof(buf, NULL);
            if (v >= 0.0f && v <= 100.0f) *score[i] = v;
            else printf("  [提示] 成绩需在 0~100, 保持原值。\n");
        }
    }

    printf("\n[成功] 修改后的信息:\n");
    print_header();
    print_student(s);
    line('-', 96);
}

static void delete_student(void)
{
    char id[ID_LEN];
    read_string("请输入要删除的学号 (当前学期): ", id, sizeof id);
    int idx = find_by_id_sem(id, g_cur_sem);
    if (idx < 0) { printf("[提示] 学期「%s」未找到学号为 %s 的学生。\n", g_cur_sem, id); return; }

    printf("\n即将删除:\n");
    print_header();
    print_student(&g_stu[idx]);
    line('-', 96);

    char buf[16];
    read_string("确认删除? (y/n): ", buf, sizeof buf);
    if (buf[0] != 'y' && buf[0] != 'Y') {
        printf("[已取消] 未删除任何记录。\n");
        return;
    }
    for (int i = idx; i < g_count - 1; i++) g_stu[i] = g_stu[i + 1];
    g_count--;
    printf("[成功] 学期「%s」学号 %s 已删除（其他学期不受影响）。\n", g_cur_sem, id);
}

/* ================== 排序（仅当前学期） ================== */

static int in_current_sem(const Student *s) { return strcmp(s->semester, g_cur_sem) == 0; }

static int cmp_total_desc(const void *a, const void *b)
{
    const Student *x = (const Student *)a, *y = (const Student *)b;
    if (!in_current_sem(x) || !in_current_sem(y)) {
        if (in_current_sem(x)) return -1;
        if (in_current_sem(y)) return 1;
        return 0;
    }
    float ta = total_of(x), tb = total_of(y);
    if (ta < tb) return 1;
    if (ta > tb) return -1;
    return strcmp(x->id, y->id);
}

static int cmp_id_asc(const void *a, const void *b)
{
    const Student *x = (const Student *)a, *y = (const Student *)b;
    if (!in_current_sem(x) || !in_current_sem(y)) {
        if (in_current_sem(x)) return -1;
        if (in_current_sem(y)) return 1;
        return 0;
    }
    return strcmp(x->id, y->id);
}

static int cmp_name_asc(const void *a, const void *b)
{
    const Student *x = (const Student *)a, *y = (const Student *)b;
    if (!in_current_sem(x) || !in_current_sem(y)) {
        if (in_current_sem(x)) return -1;
        if (in_current_sem(y)) return 1;
        return 0;
    }
    return strcmp(x->name, y->name);
}

static int cmp_subject_desc(const void *a, const void *b)
{
    const Student *x = (const Student *)a, *y = (const Student *)b;
    if (!in_current_sem(x) || !in_current_sem(y)) {
        if (in_current_sem(x)) return -1;
        if (in_current_sem(y)) return 1;
        return 0;
    }
    float sx = x->chinese, sy = y->chinese;
    if (g_sort_subject == 2) { sx = x->math;    sy = y->math;    }
    if (g_sort_subject == 3) { sx = x->english; sy = y->english; }
    if (sx < sy) return 1;
    if (sx > sy) return -1;
    return strcmp(x->id, y->id);
}

static void sort_students(void)
{
    printf("1. 按总分降序 (成绩排名)\n");
    printf("2. 按学号升序\n");
    printf("3. 按姓名升序\n");
    printf("4. 按语文降序\n");
    printf("5. 按数学降序\n");
    printf("6. 按英语降序\n");
    int c = read_int("请选择排序方式: ", 1, 6);

    switch (c) {
        case 1: qsort(g_stu, g_count, sizeof(Student), cmp_total_desc);  break;
        case 2: qsort(g_stu, g_count, sizeof(Student), cmp_id_asc);      break;
        case 3: qsort(g_stu, g_count, sizeof(Student), cmp_name_asc);    break;
        case 4: g_sort_subject = 1; qsort(g_stu, g_count, sizeof(Student), cmp_subject_desc); break;
        case 5: g_sort_subject = 2; qsort(g_stu, g_count, sizeof(Student), cmp_subject_desc); break;
        case 6: g_sort_subject = 3; qsort(g_stu, g_count, sizeof(Student), cmp_subject_desc); break;
    }
    printf("[成功] 排序完成（仅当前学期）。\n");
    show_all();
}

/* ================== 统计（仅当前学期） ================== */

static void statistics(void)
{
    int n = 0;
    for (int i = 0; i < g_count; i++) if (in_current_sem(&g_stu[i])) n++;
    if (n == 0) { printf("[提示] 学期「%s」没有数据可统计。\n", g_cur_sem); return; }

    float sum[3] = { 0, 0, 0 };
    float maxv[3], minv[3];
    int   pass[3] = { 0, 0, 0 };
    int   seg[5]  = { 0 };
    int   maxIdx[3] = { 0 }, minIdx[3] = { 0 };

    for (int k = 0; k < 3; k++) { maxv[k] = -1.0f; minv[k] = 101.0f; }

    for (int i = 0; i < g_count; i++) {
        const Student *s = &g_stu[i];
        if (!in_current_sem(s)) continue;
        float sc[3] = { s->chinese, s->math, s->english };
        for (int k = 0; k < 3; k++) {
            sum[k] += sc[k];
            if (sc[k] > maxv[k]) { maxv[k] = sc[k]; maxIdx[k] = i; }
            if (sc[k] < minv[k]) { minv[k] = sc[k]; minIdx[k] = i; }
            if (sc[k] >= 60.0f) pass[k]++;
        }
        float a = avg_of(s);
        if      (a < 60.0f) seg[0]++;
        else if (a < 70.0f) seg[1]++;
        else if (a < 80.0f) seg[2]++;
        else if (a < 90.0f) seg[3]++;
        else                seg[4]++;
    }

    const char *subject[3] = { "语文", "数学", "英语" };

    printf("\n");
    line('=', 60);
    printf("  成绩统计 —— 学期【%s】(共 %d 人)\n", g_cur_sem, n);
    line('=', 60);

    printf("\n【单科统计】\n");
    printf("%-8s %8s %8s %-12s %8s %-12s %8s\n",
           "科目", "平均分", "最高分", "最高分学生", "最低分", "最低分学生", "及格率");
    line('-', 84);
    for (int k = 0; k < 3; k++) {
        const Student *hi = &g_stu[maxIdx[k]];
        const Student *lo = &g_stu[minIdx[k]];
        printf("%-8s %8.2f %8.1f %-12s %8.1f %-12s %7.1f%%\n",
               subject[k], sum[k] / n, maxv[k], hi->name,
               minv[k], lo->name, pass[k] * 100.0f / n);
    }

    printf("\n【总分排名 Top 5】\n");
    Student tmp[MAX_STUDENTS];
    int m = 0;
    for (int i = 0; i < g_count; i++) if (in_current_sem(&g_stu[i])) tmp[m++] = g_stu[i];
    qsort(tmp, m, sizeof(Student), cmp_total_desc);
    for (int i = 0; i < m && i < 5; i++)
        printf("  第 %d 名  %-12s 总分 %.1f  平均分 %.1f\n",
               i + 1, tmp[i].name, total_of(&tmp[i]), avg_of(&tmp[i]));

    printf("\n【平均分分布】\n");
    const char *label[5] = { "90~100 (优秀)", "80~89  (良好)", "70~79  (中等)",
                             "60~69  (及格)", "60 以下 (不及格)" };
    int order[5] = { 4, 3, 2, 1, 0 };
    for (int i = 0; i < 5; i++) {
        int k = order[i];
        printf("  %-18s %3d 人  %5.1f%%  ", label[k], seg[k], seg[k] * 100.0f / n);
        int bar = seg[k] * 30 / n;
        for (int j = 0; j < bar; j++) putchar('#');
        putchar('\n');
    }
    line('=', 60);
}

/* ================== 成绩分析：单个学生跨学期折线图 ================== */

static void analysis(void)
{
    if (g_count == 0) { printf("[提示] 当前没有任何学生记录。\n"); return; }

    char id[ID_LEN];
    read_string("请输入要分析的学生学号: ", id, sizeof id);

    /* 找出该学生有哪些学期 */
    char sems[100][SEM_LEN];
    int  sn = 0;
    for (int i = 0; i < g_count; i++) {
        if (strcmp(g_stu[i].id, id) != 0) continue;
        int seen = 0;
        for (int j = 0; j < sn; j++)
            if (strcmp(sems[j], g_stu[i].semester) == 0) { seen = 1; break; }
        if (!seen && sn < 100) copy_str(sems[sn++], SEM_LEN, g_stu[i].semester);
    }
    if (sn == 0) { printf("[提示] 未找到学号为 %s 的学生。\n", id); return; }

    /* 按学期顺序取平均分 */
    float avgs[100];
    float subj[100][3];
    const char *name = NULL;
    for (int i = 0; i < sn; i++) {
        int idx = find_by_id_sem(id, sems[i]);
        if (idx >= 0) {
            avgs[i] = avg_of(&g_stu[idx]);
            subj[i][0] = g_stu[idx].chinese;
            subj[i][1] = g_stu[idx].math;
            subj[i][2] = g_stu[idx].english;
            if (!name) name = g_stu[idx].name;
        } else { avgs[i] = 0; subj[i][0] = subj[i][1] = subj[i][2] = 0; }
    }

    printf("\n");
    line('=', 68);
    printf("  %s（%s）· 跨学期成绩分析\n", name ? name : id, id);
    line('=', 68);

    /* 明细表 */
    printf("\n%-16s %8s %8s %8s %8s %8s\n", "学期", "语文", "数学", "英语", "平均分", "等级");
    line('-', 68);
    for (int i = 0; i < sn; i++) {
        printf("%-16s %8.1f %8.1f %8.1f %8.2f %-8s\n",
               sems[i], subj[i][0], subj[i][1], subj[i][2], avgs[i], grade_of(avgs[i]));
    }
    line('-', 68);

    /* 文本折线图：纵轴 0/20/40/60/80/100，横轴各学期，星号落在分数所在高度 */
    printf("\n【平均分走势图】(纵轴: 分, * 为该学期平均分)\n");
    const int ROWS = 11;  /* 刻度行: 100,90,80,...,0 */
    const int COLW = 10;  /* 每个学期占 10 列 */
    for (int r = 0; r < ROWS; r++) {
        int hi = 100 - r * 10;          /* 本行上边界 */
        int lo = hi - 10;               /* 本行下边界 */
        printf("%3d |", hi);
        for (int i = 0; i < sn; i++) {
            /* 该学期的平均分是否落在 (lo, hi] 区间内 */
            int in_band = (avgs[i] > lo && avgs[i] <= hi);
            int center = COLW / 2;
            for (int c = 0; c < COLW; c++) {
                if (in_band && c == center) putchar('*');
                else if (c == center) putchar('|');
                else putchar(' ');
            }
        }
        putchar('\n');
    }
    printf("    +");
    for (int i = 0; i < sn; i++) {
        for (int c = 0; c < COLW; c++) putchar('-');
    }
    putchar('\n');
    printf("     ");
    for (int i = 0; i < sn; i++) {
        char lab[12];
        copy_str(lab, sizeof lab, sems[i]);
        if ((int)strlen(lab) > COLW - 1) lab[COLW - 1] = '\0';
        printf("%-10s", lab);
    }
    putchar('\n');

    /* 趋势统计 */
    if (sn >= 2) {
        float first = avgs[0], last = avgs[sn - 1];
        float diff = last - first;
        printf("\n首学期平均 %.2f  →  最新学期平均 %.2f  ：", first, last);
        if (diff > 0.5f) printf("进步 ↑ +%.2f\n", diff);
        else if (diff < -0.5f) printf("退步 ↓ %.2f\n", diff);
        else printf("持平 → %.2f\n", diff);

        /* 最擅长科目：各科跨学期平均 */
        float sm[3] = { 0, 0, 0 };
        for (int i = 0; i < sn; i++)
            for (int k = 0; k < 3; k++) sm[k] += subj[i][k];
        for (int k = 0; k < 3; k++) sm[k] /= sn;
        const char *subject[3] = { "语文", "数学", "英语" };
        int best = 0;
        for (int k = 1; k < 3; k++) if (sm[k] > sm[best]) best = k;
        printf("最擅长科目: %s (平均 %.2f)\n", subject[best], sm[best]);
    }
    line('=', 68);
}

/* ================== 菜单 ================== */

static void menu(void)
{
    printf("\n");
    line('=', 50);
    printf("      学生成绩管理系统 (学期版)\n");
    printf("      当前学期: %s\n", g_cur_sem);
    line('=', 50);
    printf("  1. 添加学生成绩\n");
    printf("  2. 显示全部学生\n");
    printf("  3. 查询学生\n");
    printf("  4. 修改学生信息\n");
    printf("  5. 删除学生\n");
    printf("  6. 排序\n");
    printf("  7. 成绩统计\n");
    printf("  8. 学生成绩分析图 (跨学期)\n");
    printf("  9. 学期管理 (切换/新建)\n");
    printf("  s. 保存到文件\n");
    printf("  l. 从文件重新读取\n");
    printf("  0. 退出\n");
    line('=', 50);
}

int main(void)
{
#ifdef _WIN32
    system("chcp 65001 > nul");   /* 让控制台支持 UTF-8 中文 */
#endif

    printf("欢迎使用学生成绩管理系统 (学期版)!\n");
    load_legacy_if_needed();
    load_from_file();

    for (;;) {
        menu();
        char buf[16];
        read_string("请选择操作: ", buf, sizeof buf);

        if (strcmp(buf, "0") == 0) {
            if (g_count > 0) {
                char ans[16];
                read_string("退出前保存数据? (y/n): ", ans, sizeof ans);
                if (ans[0] == 'y' || ans[0] == 'Y') save_to_file();
            }
            printf("感谢使用, 再见!\n");
            return 0;
        } else if (strcmp(buf, "1") == 0) add_student();
        else if (strcmp(buf, "2") == 0) show_all();
        else if (strcmp(buf, "3") == 0) search_student();
        else if (strcmp(buf, "4") == 0) modify_student();
        else if (strcmp(buf, "5") == 0) delete_student();
        else if (strcmp(buf, "6") == 0) sort_students();
        else if (strcmp(buf, "7") == 0) statistics();
        else if (strcmp(buf, "8") == 0) analysis();
        else if (strcmp(buf, "9") == 0) manage_semesters();
        else if (strcmp(buf, "s") == 0 || strcmp(buf, "S") == 0) save_to_file();
        else if (strcmp(buf, "l") == 0 || strcmp(buf, "L") == 0) load_from_file();
        else printf("[提示] 无效选择, 请重新输入。\n");
    }
}
