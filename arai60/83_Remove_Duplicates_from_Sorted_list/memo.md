# 問題

83. Remove Duplicates from Sorted List

https://leetcode.com/problems/remove-duplicates-from-sorted-list

## Step.1

### 方針

ノードの先頭から全ノードを辿っていき、
重複しているノードを削除していく。
具体的には、現在のノードと次のノードの値を比較して、
同じの場合、次のノードを削除して、Listをつなぎ直す。

与えられたListがすでにソートされいるため、この内容を並びを崩さずに、不要なものだけを削除していく。

```cpp
class Solution {
public:
    ListNode* deleteDuplicates(ListNode* head) {
        ListNode* current = head;
        
        while (current != nullptr && current->next != nullptr) {
            if (current->val == current->next->val) {
                ListNode* duplicated_node = current->next;
                current->next = duplicated_node->next;
                delete duplicated_node;
            } else {
                current = current->next;
            }
        }

        return head;
    }
};
```

### 検討内容

最初は、与えられたListを破壊しない方法を考えた。
具体的には、与えられたListのvalを確認していき、重複していないもののみを
新しく作成したListに追加していく方法である。

最初はこの方法で提出したが、問題文と与えられたクラスのメンバ関数名に、deleteの文字が含まれていることに気がついた。
関数名と仕様で削除されていることが期待されているため、もとのListの内容から不要なノードを削除する方法に切り替えた。

```cpp
class Solution {
public:
    ListNode* deleteDuplicates(ListNode* head) {
        if (head == nullptr) {
            return nullptr;
        }
        
        ListNode* new_head = new ListNode(head->val);
        ListNode* new_head_last = new_head;
        ListNode* current = head;

        while (current != nullptr) {
            if (current->val != new_head_last->val) {
                ListNode* new_node = new ListNode(current->val);
                new_head_last->next = new_node;
                new_head_last = new_node;
            }

            current = current->next;
        }
        
        return new_head;
    }
};
```


## Step.2.1　（他の人のコードを読み、コードを整える）

whileを使用して全探索するStep.1の方法は特に改善点は無さそうに見えるため、
別解法等を確認する


### 再帰を使用した全探索

以下２つのPRを参考にした。

https://github.com/Tarec39/LeetCode_arai60/pull/3
https://github.com/ask-1407/leetcode/pull/5

```cpp
class Solution {
public:
    ListNode* deleteDuplicates(ListNode* head) {
        if (head == nullptr || head->next == nullptr) {
            return head;
        }

        if (head->val == head->next->val) {
            ListNode *to_delete;
            head = deleteDuplicates(head->next);
            delete to_delete;
        } else {
            head->next = deleteDuplicates(head->next);
        }
        return head;
    }
};
```

### 参考

https://github.com/Tarec39/LeetCode_arai60/pull/3/changes
https://github.com/MA-yo-TA/leetcode/blob/83-Remove-Duplicates-from-Sorted-List/83_Remove_Duplicates_from_Sorted_List/note.md


