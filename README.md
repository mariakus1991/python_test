# python_test
Практические задания по курсу python

Код:

def check_input(item):
    if isinstance(item, str):
        return True
    else: 
        return False


def get_substring(s):
    left = 0
    last_seen = {}
    max_s = ""
    max_length = 0
    for right, char in enumerate(s):
        if char in last_seen:
            left = last_seen[char] + 1
        last_seen[char] = right
        length = right - left + 1
        if length > max_length:
            max_length = length
            max_s = s[left : left + length]
    return max_s


def main(list):
    text_list = [s for s in list if check_input(s)]
    max_text = max(text_list, key=len)
    
    index = list.index(max_text)
    
    return (index, get_substring(max_text))

print(main([[0, 4, 8], "aaa", 7, "aaaaa"]))
