def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
    return arr

def quick_sort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quick_sort(left) + middle + quick_sort(right)

class AutoLearner:
    def _init_(self):
        self.current_algorithm = "bubble_sort"
        self.knowledge = {"bubble_sort": bubble_sort}
        self.performance = {}

    def learn(self, name, func):
        self.knowledge[name] = func
        print(f"🧠 [AutoLearner] ¡He aprendido '{name}'!")

    def solve(self, data, algo_name):
        if algo_name not in self.knowledge:
            print(f"❌ No conozco '{algo_name}'")
            return None, None
        algo = self.knowledge[algo_name]
        start = time.perf_counter()
        result = algo(data.copy())
        duration = time.perf_counter() - start
        self.performance[algo_name] = duration
        return result, duration

    def self_upgrade(self):
        if "quick_sort" in self.performance and "bubble_sort" in self.performance:
            b = self.performance["bubble_sort"]
            q = self.performance["quick_sort"]
            if q < b * 0.3:
                self.current_algorithm = "quick_sort"
                gain = (1 - q / b) * 100# IA-de-aprendizaje
ia 
