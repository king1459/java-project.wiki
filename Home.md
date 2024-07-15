import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ArrayNode;
import com.fasterxml.jackson.databind.node.ObjectNode;

import java.io.IOException;
import java.util.Iterator;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.StreamSupport;

public class JSONSorter {

    private static final ObjectMapper mapper = new ObjectMapper();

    public static void main(String[] args) throws IOException {
        String jsonStr = "{...}";  // Your JSON string here
        JsonNode json = mapper.readTree(jsonStr);

        JsonNode sortedJson = sortJson(json);
        String anotherGraphStr = "{...}";  // Another graph to compare
        JsonNode anotherGraph = mapper.readTree(anotherGraphStr);

        boolean areGraphsEqual = sortedJson.equals(anotherGraph);
        System.out.println("Graphs are equal: " + areGraphsEqual);
    }

    public static JsonNode sortJson(JsonNode jsonNode) {
        if (jsonNode.isObject()) {
            ObjectNode sortedObjectNode = mapper.createObjectNode();
            jsonNode.fieldNames().forEachRemaining(fieldName -> {
                JsonNode sortedChildNode = sortJson(jsonNode.get(fieldName));
                sortedObjectNode.set(fieldName, sortedChildNode);
            });

            // Sort fields by key
            List<String> sortedFieldNames = StreamSupport.stream(
                    jsonNode.spliterator(), false)
                    .map(field -> field.getKey())
                    .sorted()
                    .collect(Collectors.toList());
            ObjectNode resultNode = mapper.createObjectNode();
            for (String fieldName : sortedFieldNames) {
                resultNode.set(fieldName, sortedObjectNode.get(fieldName));
            }
            return resultNode;

        } else if (jsonNode.isArray()) {
            ArrayNode sortedArrayNode = mapper.createArrayNode();
            for (JsonNode element : jsonNode) {
                sortedArrayNode.add(sortJson(element));
            }

            // Sorting the array elements if they are objects
            List<JsonNode> sortedList = StreamSupport.stream(
                    sortedArrayNode.spliterator(), false)
                    .sorted((a, b) -> {
                        // Example sorting by a unique field "id"
                        if (a.isObject() && b.isObject() && a.has("id") && b.has("id")) {
                            return a.get("id").asText().compareTo(b.get("id").asText());
                        } else {
                            return a.toString().compareTo(b.toString());
                        }
                    })
                    .collect(Collectors.toList());
            ArrayNode resultArray = mapper.createArrayNode();
            resultArray.addAll(sortedList);
            return resultArray;
        } else {
            return jsonNode;
        }
    }
}
