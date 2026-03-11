<template>
    <div
        class="message-container"
        :class="{ 'admin-message': message.role === 'instructor' }"
        :id="message.id"
        data-testid="message-container"
    >
        <div class="message-header" data-testid="message-header">
            <span class="sender-name" data-testid="sender-name">
                {{ formattedName }}
            </span>

            <span class="timestamp">
                {{ message.timestamp }}
            </span>
        </div>

        <div class="message-content" data-testid="message-content">
            {{ message.content }}
        </div>
    </div>
</template>

<script>
export default {
    name: "ChatMessage",

    props: {
        message: {
            type: Object,
            required: true
        }
    },

    computed: {
        formattedName() {
            let name = this.message.display_name;

            if (
                this.message.role &&
                this.message.role !== "student" &&
                !name.startsWith("Anonymous")
            ) {
                name = `${name} [${this.message.role}]`;
            }

            return name;
        }
    }
};
</script>