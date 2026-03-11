<template>
    <div class="messages-area">
        <ChatMessage
            v-for="msg in messages"
            :key="msg.id"
            :message="msg"
        />
    </div>
</template>

<script>
import ChatMessage from "./ChatMessage.vue";

export default {
    name: "Chatroom",

    components: {
        ChatMessage
    },

    data() {
        return {
            messages: []
        };
    },

    methods: {
        addMessage(message) {
            this.messages.push(message);

            this.$nextTick(() => {
                const messagesArea = document.querySelector(".messages-area");
                if (!messagesArea) {
                    return;
                }

                const distanceFromBottom =
                    messagesArea.scrollHeight -
                    messagesArea.scrollTop -
                    messagesArea.clientHeight;

                if (distanceFromBottom < 110) {
                    messagesArea.scrollTop = messagesArea.scrollHeight;
                }
            });
        }
    }
};
</script>