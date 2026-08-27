# Examples

## Basic Usage

Creating a hash set, inserting elements, checking membership, removing elements, and inspecting size:

```clojure
(use HashSet)

(defn main []
  (let [s (HashSet.new)]
    (do
      (HashSet.insert! &s &@"apple")
      (HashSet.insert! &s &@"banana")
      (IO.println &(str (HashSet.contains? &s &@"apple"))) ; true
      (HashSet.remove! &s &@"apple")
      (IO.println &(str (HashSet.length &s)))))) ; 1
```
